# Plan: Fix Create Assignment Modal Confirmation & Rubric Parser

**Created:** November 14, 2025  
**Updated:** November 14, 2025 - 2:00 PM  
**Priority:** 🔴 **CRITICAL**  
**Estimated Time:** 2-3 hours  
**Branch:** `feature/assignment-modal-fix`

---

## � ROOT CAUSE DISCOVERED

### **CRITICAL BUG: Rubric Parser Fails Silently**

**Actual Problem:**
The rubric parser expects a specific format and **throws an error** when it doesn't match, but the error is **caught and logged only to console** - the user sees nothing!

**Terminal Log Evidence:**
```
Failed to parse rubric during assignment creation: Error: No categories found in rubric text. 
Expected format: "**Category (XX pts):**"
```

**What's Happening:**
1. User pastes valid rubric (score-based format)
2. Parser expects: `**Category (XX pts):**` format
3. User's rubric has: `Score: 4\nIdeas & Development\n...` format
4. Parser throws error
5. Error is caught and logged (line 66-69 in assignments.ts)
6. Assignment **DOES save** but **without rubric_json**
7. User sees no error, no success - just silence
8. Modal stays open, user confused

**Code Location:**
```typescript
// netlify/functions/assignments.ts:66-69
catch (parseError) {
  console.warn('Failed to parse rubric during assignment creation:', parseError);
  // Continue without rubric_json - can be populated later
}
// ❌ NO USER FEEDBACK!
```

---

## 📋 Problem Statement

### Issue #1: Silent Rubric Parser Failure (CRITICAL)
**Problem:** Parser fails but user gets no feedback.

**Current Behavior:**
- Paste rubric in non-standard format
- Click "Create Assignment"
- Parser fails silently
- Assignment saves without rubric_json
- Modal stays open
- No error message
- User thinks it didn't save

**Expected Behavior:**
- Parser fails → Show clear error message
- Tell user what format is expected
- OR: Make parser more flexible to handle different formats
- OR: Save anyway and show warning

---

### Issue #2: No Save Confirmation (Shana's Feedback)
**Problem:** Even when save succeeds, no confirmation shown.

**Current Behavior:**
- Click "Create Assignment"
- Modal closes (if successful)
- No success message
- User unsure if save worked

**Expected Behavior:**
- Show loading state
- Show success toast
- Modal closes
- User confident save worked

---

### Issue #3: Rubric Format Too Restrictive
**Problem:** Parser only accepts one specific format.

**User's Rubric Format (Valid but not parsed):**
```
Score: 4
Ideas & Development
The writer demonstrates...

Score: 3
Ideas & Development
The writer demonstrates...
```

**Expected Format (What parser wants):**
```
**Ideas & Development (25 pts):**
- Excellent: 25 pts
- Good: 20 pts
```

**Root Cause:**
- Parser in `rubricParser.ts` expects markdown headers with point values
- User's rubric is score-level based (4, 3, 2, 1, 0)
- Parser throws error instead of handling gracefully

---

## 🎯 Goals

1. **Fix Silent Failure** - Show error when rubric parser fails
2. **Add Save Confirmation** - Toast message on successful save
3. **Add Loading State** - Show spinner/progress during save
4. **Save Anyway** - Don't block save if parser fails (rubric_json can be null)
5. **Better Error Messages** - Tell user what went wrong and what to do

---

## 💡 Solution Strategy

### Option A: Quick Fix (Recommended - 1-2 hours)
**Save assignment even if parser fails, show appropriate message**

1. Backend returns parse error in response
2. Frontend shows warning toast but confirms save
3. User knows assignment saved but rubric needs manual entry

**Pros:**
- Quick to implement
- Doesn't block users
- Assignment still saves
- Clear feedback

**Cons:**
- Rubric_json will be null (can populate later)
- User needs to re-enter rubric or use "Enhance with AI"

---

### Option B: Make Parser Flexible (Future - 3-4 hours)
**Enhance parser to handle multiple rubric formats**

1. Detect rubric format (score-based vs point-based)
2. Parse accordingly
3. Convert to standard rubric_json

**Pros:**
- Handles all rubric formats
- Better UX
- No manual re-entry

**Cons:**
- More complex
- Takes longer
- May still have edge cases

---

## 🔍 Current Implementation

### File: `src/components/CreateAssignmentModal.tsx`

**Current Save Flow:**
```typescript
const handleSubmit = async () => {
  // Validation
  // Call API
  // Close modal
  // No confirmation!
};
```

**Issues:**
- No loading state
- No error handling UI
- No success message
- Modal closes immediately

---

## 💡 Proposed Solution

### Phase 1: Add Confirmation & Loading (1-2 hours)

**Changes to CreateAssignmentModal.tsx:**

1. **Add Loading State**
   ```typescript
   const [isSaving, setIsSaving] = useState(false);
   ```

2. **Add Success Toast**
   ```typescript
   import { useToast } from '@/components/ui/use-toast';
   
   const { toast } = useToast();
   
   const handleSubmit = async () => {
     setIsSaving(true);
     try {
       await createAssignment(...);
       toast({
         title: "Assignment Created",
         description: `"${title}" has been saved successfully.`,
         variant: "success",
       });
       onClose();
     } catch (error) {
       toast({
         title: "Error",
         description: "Failed to create assignment. Please try again.",
         variant: "destructive",
       });
     } finally {
       setIsSaving(false);
     }
   };
   ```

3. **Update Button UI**
   ```typescript
   <Button onClick={handleSubmit} disabled={isSaving}>
     {isSaving ? (
       <>
         <Loader2 className="mr-2 h-4 w-4 animate-spin" />
         Creating...
       </>
     ) : (
       'Create Assignment'
     )}
   </Button>
   ```

4. **Add Progress for Large Rubrics**
   ```typescript
   // Detect large rubric
   const isLargeRubric = criteria.length > 2000;
   
   {isLargeRubric && isSaving && (
     <div className="text-sm text-muted-foreground">
       Processing large rubric... This may take a moment.
     </div>
   )}
   ```

---

### Phase 2: Blob Storage for Large Rubrics (2-3 hours) - OPTIONAL

**Research Needed:**
- Review gift-of-time-assistant blob storage implementation
- Determine threshold (e.g., >5000 chars = blob storage)
- Design migration for existing large rubrics

**Database Changes:**
```sql
ALTER TABLE grader.assignments
ADD COLUMN rubric_blob_url text;

-- Migration: Move large rubrics to blob storage
-- Keep grading_criteria for small rubrics
-- Use rubric_blob_url for large rubrics
```

**API Changes:**
```typescript
// netlify/functions/assignments.ts
if (criteria.length > 5000) {
  // Upload to blob storage
  const blobUrl = await uploadToBlob(criteria);
  assignment.rubric_blob_url = blobUrl;
  assignment.grading_criteria = '[See attached rubric]';
} else {
  assignment.grading_criteria = criteria;
}
```

**Frontend Changes:**
```typescript
// Fetch rubric from blob if needed
const rubric = assignment.rubric_blob_url
  ? await fetchFromBlob(assignment.rubric_blob_url)
  : assignment.grading_criteria;
```

---

## 📊 Implementation Plan - Option A (Quick Fix)

### STEP 1: Update Backend to Return Parse Warnings (30 min)

**File:** `netlify/functions/assignments.ts`

**Changes:**
```typescript
// Line 66-69: Instead of just logging, return warning in response
catch (parseError) {
  console.warn('Failed to parse rubric during assignment creation:', parseError);
  parseWarning = parseError.message; // Store warning
}

// In response (line 100+):
return {
  statusCode: 201,
  body: JSON.stringify({
    ...result[0],
    parseWarning: parseWarning || null  // Include warning if present
  })
};
```

**Tasks:**
- [ ] Add `parseWarning` variable to track parser errors
- [ ] Return `parseWarning` in response body
- [ ] Test that warning is returned when parser fails

---

### STEP 2: Add Confirmation & Error Handling to Frontend (1 hour)

**File:** `src/components/CreateAssignmentModal.tsx`

**Changes:**

1. **Add Loading State**
   ```typescript
   const [isSaving, setIsSaving] = useState(false);
   ```

2. **Add Toast Hook**
   ```typescript
   import { useToast } from '@/components/ui/use-toast';
   const { toast } = useToast();
   ```

3. **Update handleSubmit**
   ```typescript
   const handleSubmit = async () => {
     setIsSaving(true);
     try {
       const response = await createAssignment({...});
       
       // Check for parse warning
       if (response.parseWarning) {
         toast({
           title: "Assignment Saved (with warning)",
           description: "Assignment created but rubric format not recognized. Use 'Enhance with AI' or enter rubric in standard format.",
           variant: "warning",
           duration: 8000,
         });
       } else {
         toast({
           title: "Assignment Created",
           description: `"${title}" has been saved successfully.`,
           variant: "success",
         });
       }
       
       onClose();
       onSuccess?.(); // Refresh assignment list
     } catch (error) {
       toast({
         title: "Error",
         description: error.message || "Failed to create assignment",
         variant: "destructive",
       });
       // Keep modal open on error
     } finally {
       setIsSaving(false);
     }
   };
   ```

4. **Update Button UI**
   ```typescript
   <Button onClick={handleSubmit} disabled={isSaving}>
     {isSaving ? (
       <>
         <Loader2 className="mr-2 h-4 w-4 animate-spin" />
         Creating...
       </>
     ) : (
       '+ Create Assignment'
     )}
   </Button>
   ```

**Tasks:**
- [ ] Add `isSaving` state
- [ ] Import toast hook
- [ ] Update handleSubmit with try/catch
- [ ] Handle `parseWarning` in response
- [ ] Show success toast (green)
- [ ] Show warning toast (yellow) for parse failures
- [ ] Show error toast (red) for save failures
- [ ] Update button to show loading state
- [ ] Close modal only on success
- [ ] Keep modal open on error

**Time:** 1 hour  
**Files:** `src/components/CreateAssignmentModal.tsx`

---

### STEP 3: Add Edit Assignment Feature (1 hour)

**Problem:** No way to edit assignments after creation. If rubric fails to parse or needs correction, user is stuck.

**Solution:** Add edit functionality to assignment list.

**Files to Modify:**

1. **`src/pages/Dashboard.tsx` or Assignment List Component**
   - Add "Edit" button/icon next to each assignment
   - Pass assignment data to modal

2. **`src/components/CreateAssignmentModal.tsx`**
   - Rename to `AssignmentModal.tsx` (handles both create and edit)
   - Add `mode` prop: `'create' | 'edit'`
   - Add `existingAssignment` prop for edit mode
   - Pre-populate form fields in edit mode
   - Change button text: "Create Assignment" vs "Update Assignment"
   - Call different API endpoint for update

3. **`netlify/functions/assignments.ts`**
   - Add PUT/PATCH handler for updates
   - Validate assignment_id
   - Update database record
   - Return updated assignment with parseWarning if applicable

**Implementation:**

```typescript
// src/components/AssignmentModal.tsx (renamed from CreateAssignmentModal)
interface AssignmentModalProps {
  isOpen: boolean;
  onClose: () => void;
  onSuccess?: () => void;
  mode: 'create' | 'edit';
  existingAssignment?: Assignment | null;
}

export function AssignmentModal({ 
  isOpen, 
  onClose, 
  onSuccess, 
  mode = 'create',
  existingAssignment 
}: AssignmentModalProps) {
  // Pre-populate form in edit mode
  useEffect(() => {
    if (mode === 'edit' && existingAssignment) {
      setTitle(existingAssignment.title);
      setDescription(existingAssignment.description || '');
      setCriteria(existingAssignment.grading_criteria || '');
      setDocumentType(existingAssignment.document_type || '');
      setTotalPoints(existingAssignment.total_points || 100);
    }
  }, [mode, existingAssignment]);

  const handleSubmit = async () => {
    setIsSaving(true);
    try {
      if (mode === 'edit') {
        // Update existing assignment
        const response = await updateAssignment(existingAssignment.id, {...});
        toast({
          title: "Assignment Updated",
          description: `"${title}" has been updated successfully.`,
          variant: "success",
        });
      } else {
        // Create new assignment
        const response = await createAssignment({...});
        // ... existing create logic
      }
      onClose();
      onSuccess?.();
    } catch (error) {
      // ... error handling
    } finally {
      setIsSaving(false);
    }
  };

  return (
    <Dialog open={isOpen} onOpenChange={onClose}>
      <DialogContent>
        <DialogHeader>
          <DialogTitle>
            {mode === 'edit' ? 'Edit Assignment' : 'New Assignment'}
          </DialogTitle>
        </DialogHeader>
        
        {/* Form fields */}
        
        <Button onClick={handleSubmit} disabled={isSaving}>
          {isSaving ? (
            <>
              <Loader2 className="mr-2 h-4 w-4 animate-spin" />
              {mode === 'edit' ? 'Updating...' : 'Creating...'}
            </>
          ) : (
            mode === 'edit' ? 'Update Assignment' : '+ Create Assignment'
          )}
        </Button>
      </DialogContent>
    </Dialog>
  );
}
```

**Backend Update Function:**

```typescript
// netlify/functions/assignments.ts
// Add to existing handler
if (event.httpMethod === 'PUT' || event.httpMethod === 'PATCH') {
  const { assignment_id, title, description, grading_criteria, document_type, total_points } = JSON.parse(event.body);
  
  // Parse rubric
  let rubricJson = null;
  let parseWarning = null;
  if (grading_criteria && grading_criteria.trim().length > 0) {
    try {
      const parsedRubric = parseTeacherRubric(
        grading_criteria.trim(),
        assignment_id,
        total_points || 100
      );
      if (isValidRubric(parsedRubric)) {
        rubricJson = parsedRubric;
      }
    } catch (parseError) {
      console.warn('Failed to parse rubric during update:', parseError);
      parseWarning = parseError.message;
    }
  }
  
  // Update assignment
  const result = await sql`
    UPDATE grader.assignments
    SET 
      title = ${title.trim()},
      description = ${description?.trim() || null},
      grading_criteria = ${grading_criteria?.trim() || null},
      document_type = ${document_type || null},
      total_points = ${total_points || 100},
      rubric_json = ${rubricJson ? JSON.stringify(rubricJson) : null}
    WHERE assignment_id = ${assignment_id}
    AND tenant_id = ${tenant_id}
    RETURNING *
  `;
  
  return {
    statusCode: 200,
    body: JSON.stringify({
      ...result[0],
      parseWarning: parseWarning || null
    })
  };
}
```

**UI Changes:**

**Location:** Dashboard "By Assignment" view - Add Edit button next to trash icon

```typescript
// In Dashboard.tsx - Assignment card in "By Assignment" view
// Current layout shows: [Assignment Name] [Trash Icon] [Dropdown Arrow]
// New layout: [Assignment Name] [Edit Icon] [Trash Icon] [Dropdown Arrow]

<div className="assignment-card">
  <div className="flex items-center justify-between">
    <div>
      <h3>{assignment.title}</h3>
      <p className="text-sm text-gray-500">{assignment.submission_count} submissions</p>
    </div>
    
    <div className="flex items-center gap-2">
      {/* NEW: Edit button */}
      <button
        onClick={(e) => {
          e.stopPropagation(); // Prevent card expansion
          setEditingAssignment(assignment);
          setModalMode('edit');
          setModalOpen(true);
        }}
        className="text-blue-600 hover:text-blue-800 p-1"
        title="Edit assignment"
      >
        <Pencil className="w-4 h-4" />
      </button>
      
      {/* Existing: Delete button */}
      <button
        onClick={(e) => {
          e.stopPropagation();
          handleDeleteAssignment(assignment.id);
        }}
        className="text-red-600 hover:text-red-800 p-1"
        title="Delete assignment"
      >
        <Trash2 className="w-4 h-4" />
      </button>
      
      {/* Existing: Expand/collapse button */}
      <button onClick={() => toggleExpand(assignment.id)}>
        <ChevronDown className={`w-4 h-4 ${expanded ? 'rotate-180' : ''}`} />
      </button>
    </div>
  </div>
</div>

{/* Modal for both create and edit */}
<AssignmentModal
  isOpen={modalOpen}
  onClose={() => {
    setModalOpen(false);
    setEditingAssignment(null);
    setModalMode('create');
  }}
  onSuccess={refetchAssignments}
  mode={modalMode}
  existingAssignment={editingAssignment}
/>
```

**Visual Result:**
```
┌────────────────────────────────────────────────────────┐
│ 📄 Personal Narrative E              [✏️] [🗑️] [▼]    │
│    12 submissions                                      │
└────────────────────────────────────────────────────────┘
│ 📄 Informational                     [✏️] [🗑️] [▼]    │
│    1 submission                                        │
└────────────────────────────────────────────────────────┘
```

**Icon Order (left to right):**
1. Assignment name + submission count
2. **✏️ Edit button** (NEW - blue)
3. 🗑️ Delete button (existing - red)
4. ▼ Expand button (existing - gray)
```

**Tasks:**
- [ ] Rename CreateAssignmentModal to AssignmentModal
- [ ] Add `mode` and `existingAssignment` props
- [ ] Pre-populate form fields in edit mode
- [ ] Add PUT/PATCH handler to assignments.ts
- [ ] Add updateAssignment function to API client
- [ ] Add Edit button to assignment list
- [ ] Update all imports (CreateAssignmentModal → AssignmentModal)
- [ ] Test create flow still works
- [ ] Test edit flow with standard rubric
- [ ] Test edit flow with score-based rubric (should show warning)
- [ ] Test edit flow fixes failed parse from screenshot

**Time:** 1 hour  
**Files:** 
- `src/components/CreateAssignmentModal.tsx` → `src/components/AssignmentModal.tsx`
- `netlify/functions/assignments.ts`
- `src/lib/api.ts`
- `src/pages/Dashboard.tsx` (or wherever assignments are listed)

---

### STEP 4: Research Blob Storage (Optional - Future)
- [ ] Review gift-of-time-assistant blob implementation
- [ ] Determine if blob storage is needed
- [ ] Check current largest rubric size in database
- [ ] Decide on threshold (characters)
- [ ] Document blob storage pattern

**Time:** 30 minutes  
**Decision Point:** Do we need blob storage?

---

### STEP 3: Implement Blob Storage (If Needed)
- [ ] Add `rubric_blob_url` column to assignments table
- [ ] Create blob upload function
- [ ] Update assignments API to use blob for large rubrics
- [ ] Update get-submission to fetch from blob
- [ ] Create migration script for existing large rubrics
- [ ] Test with 7-page rubric
- [ ] Update CreateAssignmentModal to show blob upload progress

**Time:** 2-3 hours  
**Files:** 
- `migrations/add_rubric_blob_url.sql`
- `netlify/functions/assignments.ts`
- `netlify/functions/get-submission.ts`
- `src/lib/api.ts`
- `src/components/CreateAssignmentModal.tsx`

---

## 🧪 Testing Checklist

### Test Case 1: Standard Format Rubric (Parser Succeeds)
**Rubric:**
```
**Ideas & Development (25 pts):**
- Excellent work
```

**Expected:**
- [ ] Loading spinner shows
- [ ] Green success toast: "Assignment Created"
- [ ] Modal closes
- [ ] Assignment appears in list
- [ ] rubric_json populated in database

---

### Test Case 2: Score-Based Rubric (Parser Fails - User's Format)
**Rubric:**
```
Score: 4
Ideas & Development
The writer demonstrates...

Score: 3
Ideas & Development
...
```

**Expected:**
- [ ] Loading spinner shows
- [ ] Yellow warning toast: "Assignment Saved (with warning)"
- [ ] Toast message: "Assignment created but rubric format not recognized..."
- [ ] Modal closes
- [ ] Assignment appears in list
- [ ] rubric_json is NULL in database
- [ ] grading_criteria contains full text

---

### Test Case 3: Empty Rubric
**Rubric:** (empty)

**Expected:**
- [ ] Loading spinner shows
- [ ] Green success toast (no warning)
- [ ] Modal closes
- [ ] Assignment saves with NULL rubric

---

### Test Case 4: Network Error
**Action:** Disconnect network, try to save

**Expected:**
- [ ] Loading spinner shows
- [ ] Red error toast: "Failed to create assignment"
- [ ] Modal stays open
- [ ] Can retry after reconnecting

---

### Test Case 5: Very Large Rubric (7 pages)
**Rubric:** Miranda's 7-page rubric

**Expected:**
- [ ] Loading spinner shows (may take 5-10 seconds)
- [ ] Success or warning toast (depending on format)
- [ ] Modal closes
- [ ] Assignment saves
- [ ] Full rubric text stored in grading_criteria

---

### Edge Cases
- [ ] Special characters in rubric (quotes, apostrophes)
- [ ] Rubric with HTML/markdown
- [ ] Duplicate assignment title
- [ ] Missing required fields (title)
- [ ] Very long assignment title (>255 chars)

---

## 📝 Success Criteria

### Must Have (Phase 1)
- ✅ Loading spinner shows during save
- ✅ Success toast appears on successful save
- ✅ Error toast appears on failed save
- ✅ Button disabled during save
- ✅ Clear feedback for large rubrics
- ✅ No confusion about save status

### Nice to Have (Phase 2)
- ✅ Blob storage for rubrics > 5000 chars
- ✅ Migration for existing large rubrics
- ✅ Progress indicator for blob upload
- ✅ Faster save times for large rubrics

---

## 🔗 Related Files

**Frontend:**
- `src/components/CreateAssignmentModal.tsx` - Main file to modify
- `src/components/ui/use-toast.tsx` - Toast hook
- `src/lib/api.ts` - API client

**Backend:**
- `netlify/functions/assignments.ts` - Create assignment endpoint
- `netlify/functions/get-submission.ts` - Fetch assignment data

**Database:**
- `grader.assignments` table - Current storage
- Potential: `rubric_blob_url` column

---

## 📚 Research: Blob Storage Pattern

### Questions to Answer:
1. How does gift-of-time-assistant use Netlify Blobs?
2. What's the file upload pattern?
3. How are blob URLs stored and retrieved?
4. What's the blob size limit?
5. How to handle blob cleanup on assignment delete?

### Files to Review in gift-of-time-assistant:
- Blob upload functions
- Blob storage configuration
- Blob URL handling
- File size limits

---

## 🎯 Timeline

**Phase 1 (Required):** 1-2 hours
- Add confirmation and loading states
- Test thoroughly
- Deploy to production

**Phase 2 (Optional):** 2-3 hours
- Research blob storage
- Implement if needed
- Migrate existing large rubrics

**Total:** 3-5 hours (depending on blob storage decision)

---

## 📌 Key Insights

### Why Assignment Appeared Not to Save:
1. **Parser failed** → Error caught silently
2. **Assignment DID save** → But without rubric_json
3. **Modal stayed open** → No success/error feedback
4. **User confused** → Thought it failed completely

### The Fix:
1. **Return parse warning** from backend
2. **Show warning toast** on frontend
3. **Assignment still saves** (with NULL rubric_json)
4. **User knows what happened** and what to do next

### Why This Works:
- ✅ Doesn't block users
- ✅ Assignment saves successfully
- ✅ Clear feedback about rubric issue
- ✅ User can use "Enhance with AI" to fix rubric
- ✅ Or manually re-enter in correct format
- ✅ Quick to implement (1.5 hours)

---

## 🎯 Timeline

**Total Time:** 2.5 hours

**STEP 1:** Backend - Add parseWarning (30 min)
- Add parseWarning to response
- Test warning is returned

**STEP 2:** Frontend - Add Confirmation (1 hour)
- Add loading state
- Add toast notifications
- Handle parse warnings
- Update button UI
- Test all scenarios

**STEP 3:** Add Edit Assignment Feature (1 hour)
- Rename modal component
- Add edit mode
- Add PUT/PATCH handler
- Add Edit button to UI
- Test create and edit flows

---

## 📋 Next Steps

1. **Implement STEP 1** - Backend parseWarning (30 min)
2. **Implement STEP 2** - Frontend confirmation (1 hour)
3. **Implement STEP 3** - Edit assignment feature (1 hour)
4. **Test with user's rubric** - Verify warning shows and edit works
5. **Fix the failed assignment** - Use edit feature to correct rubric
6. **Deploy to production** - Get user feedback
7. **Future:** Consider Option B (flexible parser) if needed

---

## 🔮 Future Enhancements (Optional)

### Option B: Flexible Rubric Parser
If we want to support score-based rubrics automatically:

**Detect Format:**
```typescript
function detectRubricFormat(text: string): 'point-based' | 'score-based' | 'unknown' {
  if (text.match(/\*\*.*\(.*pts\):\*\*/)) return 'point-based';
  if (text.match(/Score:\s*\d+/)) return 'score-based';
  return 'unknown';
}
```

**Parse Score-Based:**
```typescript
function parseScoreBasedRubric(text: string): RubricJSON {
  // Extract score levels (4, 3, 2, 1, 0)
  // Extract categories under each score
  // Convert to standard rubric format
  // Return RubricJSON
}
```

**Time:** 3-4 hours  
**Priority:** LOW (only if users frequently use score-based rubrics)

---

## ✅ COMPLETED: Update Settings Modal Prompt

### Issue: Settings Modal Shows Old Rubric Prompt
**Status:** ✅ COMPLETE

**Solution:**
- Updated rubric enhancement prompt in `enhance-rubric.ts` ✅
- Updated Settings Modal DEFAULT_RUBRIC_PROMPT ✅
- Users now see accurate information about how rubric enhancement works ✅

**What Needs Updating:**
The Settings Modal "Rubric Enhancement" tab shows:
```
- Uses a 100-point scale  ❌ (Should be: Uses specified total points)
- Transform simple grading rules  ❌ (Should mention: preserves comprehensive rubrics)
```

**Files to Update:**
- `src/components/SettingsModal.tsx` - Update default rubric prompt text
- Match the new prompt from `netlify/functions/enhance-rubric.ts` (lines 109-143)

**New Prompt Should Say:**
```
Your task depends on the input provided:

IF the input is a COMPREHENSIVE RUBRIC (detailed scoring criteria):
- Keep ALL scoring criteria EXACTLY as written
- ONLY reformat to match required structure
- Use EXACTLY {totalPoints} total points
- Preserve teacher's exact wording

IF the input is SIMPLE RULES (brief guidelines):
- Create detailed, comprehensive rubric
- Use EXACTLY {totalPoints} total points
- Create 4-8 categories with performance levels
```

**Priority:** HIGH - Users need to see accurate information

---

## ⚠️ Known Issues

### Issue: OK Button Not Closing Modal
**Status:** DEFERRED - Use X button workaround for now

**Problem:**
- Success/warning message displays correctly ✅
- OK button click is detected (console log shows) ✅
- `handleDismissMessage` is called ✅
- `onClose()` is called ✅
- But modal doesn't close ❌

**Workaround:**
- Use X button in top-right to close modal
- Assignment IS saved successfully
- This is a UI issue only, not a data issue

**Investigation Needed:**
- Check if parent component's `isOpen` state is updating
- Check if there's a re-render loop preventing close
- Check if React Query is causing state issues
- Possible conflict with `useEffect` cleanup

**Files Involved:**
- `src/components/CreateAssignmentModal.tsx` (lines 60-74)
- `src/pages/Dashboard.tsx` (lines 448-451)

**Priority:** LOW - Functionality works, just UX issue

---

## ✅ Definition of Done

### STEP 1 & 2: Confirmation & Warnings
- [x] Backend returns parseWarning in response
- [x] Frontend shows loading spinner during save
- [x] Success message shows on successful save (green)
- [x] Warning message shows when parser fails (yellow)
- [ ] ~~Error toast shows on network/save failure (red)~~ (uses alert for now)
- [ ] ~~Modal closes when OK clicked~~ (KNOWN ISSUE - use X button)
- [x] Modal stays open on error (can retry)
- [x] Button disabled during save
- [x] Assignment saves even if parser fails
- [x] User's rubric (score-based) triggers warning
- [x] Standard rubric (point-based) saves without warning
- [x] No double submission bug

### STEP 3: Edit Assignment
- [ ] Edit button appears on assignment list
- [ ] Modal opens in edit mode with pre-populated fields
- [ ] Can edit title, description, rubric, document type, total points
- [ ] PUT/PATCH endpoint updates assignment
- [ ] Update shows success/warning toast
- [ ] Assignment list refreshes after edit
- [ ] Can fix the failed assignment from database screenshot
- [ ] Edit mode handles parse warnings same as create mode

### Overall
- [ ] All test cases pass
- [ ] Create flow still works
- [ ] Edit flow works for all assignment types
- [ ] Failed assignment can be corrected
- [ ] Deployed to production
- [ ] User confirms fix works
