# Test-Cases
### 💰 Ksak Test Cases

| ID | Test Case Title | Preconditions | Steps | Expected Result | Status | Notes |
|----|----------------|---------------|-------|----------------|--------|-------|
| TC_KSAK_001 | Add expense with valid data | User logged in | 1. Click “Add Transaction”<br>2. Choose category: Groceries<br>3. Enter amount: 100 USD<br>4. Fill in "What you spend on?" field<br>5. Click Save Transaction | Expense is added and shown in the list | Passed | - |
| TC_KSAK_002 | Add expense with empty fields | User logged in | 1. Click “Add Transaction”<br>2. Leave amount field empty<br>3. Click Save Transaction | Save transaction button must be disabled | Passed | - |
| TC_KSAK_003 | Edit existing expense | User has at least one expense | 1. Select an existing expense<br>2. Tap "Edit"<br>3. Change amount<br>4. Save transaction | Expense updates correctly | Passed | - |
| TC_KSAK_004 | Delete Expense | User has at least one expense | 1. Select an expense<br>2. Click Delete | Expense is removed and balance updates | Passed | - |
| TC_KSAK_005 | Filter expenses by category | User has multiple expenses with different categories | 1. Go to Expenses list<br>2. Click “Filter”<br>3. Select a category (e.g., Gifts) | Only expenses from selected category are displayed | Passed | - |
| TC_KSAK_006 | Check balance calculation | User is logged in | 1. Note current balance<br>2. Add new expense (e.g., 100 USD)<br>3. Check updated balance | Balance decreases correctly by entered amount | Passed | - |
| TC_KSAK_007 | Add expense with future date | User is logged in | 1. Open 'Add Transaction' screen<br>2. Enter amount: 100 USD<br>3. Enter description: 'Taxi'<br>4. Select future date: 2026-09-01<br>5. Click "Save Transaction" | System displays error message or saves transaction correctly | Failed | App allows selecting a future date, but it does not appear in the expense list after saving. Validation/display logic may need correction. |
| TC_KSAK_008 | Add expense with special characters in title | User logged in | 1. Click “Add Transaction”<br>2. Enter title: @#$%^&*<br>3. Enter valid amount<br>4. Click Save | System either accepts input or shows validation error properly | Passed | - |
| TC_KSAK_009 | Add expense with very large amount | User logged in | 1. Click “Add Transaction”<br>2. Enter very large amount (e.g., 1,000,000)<br>3. Click "Save Transaction" | System handles large value correctly or shows validation error | Passed | - |
| TC_KSAK_010 | Add expense with negative amount | User logged in | 1. Click “Add Transaction”<br>2. Enter amount: -100<br>3. Click Save | System shows validation error and does not allow saving | Passed | - |

### 🏋️‍♀️ Leanzer Test Cases

| ID | Test Case Title | Preconditions | Steps | Expected Result | Status | Notes |
|----|----------------|---------------|-------|----------------|--------|-------|
| TC_LEAN_001 | Add a new exercise | User logged in, has a subscription | 1. Click “Add Exercise”<br>2. Enter exercise name and reps<br>3. Click Save | Exercise is added and displayed | Passed | - |
| TC_LEAN_002 | Add meal | User logged in, has a subscription | 1. Click “Add Meal”<br>2. Add ingredients<br>3. Enter meal name<br>4. Click Save | Meal is added and shown in daily list | Passed | - |
| TC_LEAN_003 | Add meal entry with photo | User logged in, has a subscription | 1. Click “Add Meal”<br>2. Add ingredients<br>3. Enter meal name<br>4. Click ‘Upload Photo’<br>5. Select a valid image file<br>6. Click Save | Meal is added with photo displayed in daily list | Passed | Test with JPG, PNG files |
| TC_LEAN_004 | Delete meal | User is logged in and has at least one meal | 1. Go to Meals section<br>2. Select an existing meal<br>3. Click “Delete”<br>4. Confirm deletion (if popup appears) | Meal is removed from the list and daily summary updates correctly | Passed | - |
| TC_LEAN_005 | Edit meal | User is logged in and has at least one meal | 1. Go to Meals section<br>2. Select a meal<br>3. Click “Edit”<br>4. Change meal name or calories<br>5. Click Save | Meal is updated and changes are reflected in the list and summary | Passed | - |
| TC_LEAN_006 | Add water intake | User logged in, has a subscription | 1. Go to Water section<br>2. Click “Add Water”<br>3. Enter amount (e.g., 250 ml)<br>4. Click Save | Water intake is added and total daily intake updates correctly | Passed | - |
| TC_LEAN_007 | Upload invalid file type for profile picture | User logged in | 1. Go to Profile<br>2. Click “Upload Photo”<br>3. Select unsupported file (e.g., PDF or TXT)<br>4. Click Upload | App shows error message and does not allow upload | Passed | Test different invalid formats |
| TC_LEAN_008 | Add meal without name (required field) | User logged in, has a subscription | 1. Go to “Add Meal”<br>2. Leave meal name empty<br>3. Fill other fields (optional)<br>4. Click Save | App shows validation error and prevents saving | Passed | Verify error message clarity |
| TC_LEAN_009 | Change unit system and verify height update | User is logged in and has height set in profile | 1. Go to Settings<br>2. Change unit system from Metric to Imperial<br>3. Navigate to Profile<br>4. Check displayed height | Height value is converted correctly (cm → ft/in) and displayed consistently | Failed | After changing the unit system to Imperial, the height is still displayed in cm instead of ft/in. Conversion is not applied correctly. |
| TC_LEAN_010 | Verify supplement can be added with empty optional fields | User is logged in and has access to Supplements section | 1. Go to “Supplements” section<br>2. Click “Add Supplement”<br>3. Leave optional fields empty<br>4. Click Save | Supplement is successfully saved without filling optional fields | Failed | Supplement not saved when optional fields are empty; system should allow saving. |
