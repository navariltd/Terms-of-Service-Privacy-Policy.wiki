
To maintain high code quality, avoid bottlenecks during review, and foster a smooth collaboration environment, please adhere to the following guidelines when submitting Pull Requests (PRs):

----------

### **1. Avoid Large Pull Requests**

Large PRs are discouraged because:

-   They are **harder to review** thoroughly and may delay approvals(lets assume the team grows).
    
-   They increase the likelihood of **merge conflicts**.
    
-   Debugging issues becomes more complex as changes span multiple unrelated files or features.
    
-   Reverting changes (if needed) becomes riskier and more disruptive.
    

**✅ Recommendation**: Break your changes into smaller, logical chunks and submit them separately.

----------

### **2. Dashboards**

When building or modifying dashboards:

-   **Add only a few number cards at a time.**
    
-   Each card or group of related cards should be implemented and tested in isolation.
    
-   **Open a PR once that portion is complete.**
    
----------

### **3. Reports**

For custom or standard reports:

-   Implement **one report per PR**.
    
-   Ensure all necessary columns, filters, and logic are complete before opening the PR.
    
-   Validate the report results and performance on sample data.
    
----------

### **4. Use Meaningful PR Titles and Descriptions**

-   PR titles should clearly state what is being changed, e.g., `Add Monthly Sales Report` or `Add Customer Distribution Dashboard Cards`.
    
-   Use the PR **description** to outline:
    
    -   What the PR introduces or fixes.
        
    -   Screenshots (for UI-related changes) - if its a feature.
        
    -   Test instructions or affected areas.
        
----------

### **5. Follow Branch Naming Conventions**

Use a consistent and descriptive branch naming format such as:

`feature/add-sales-dashboard
bugfix/fix-null-pointer-in-report
enhancement/update-tax-category-behavior` 

Avoid generic names like `new-feature`, `test`, or `dashboard-work`.

----------

### **6. Keep Commits Clean and Focused**

-   Each commit should represent a meaningful, atomic change.
-   Avoid committing large unrelated changes together.
-   Use clear commit messages that explain the purpose (e.g., `Fix: Add hs_code on taxes table on Item Master`).

----------

### **7. Validate Locally Before Opening a PR**

-   Ensure your code does not break existing functionality.
-   Run the app locally and confirm UI and backend changes are working as expected.
-   Check that automated tests (if applicable) pass successfully - If time allows.

----------

### **8. Avoid Including Debug Statements**
-  Been a victim of this.
-   Remove all `console.log`, `frappe.msgprint`, or debugging code before committing.    
----------

### **9. Assign a Reviewer and Tag Appropriately**

-   Once your PR is ready, assign a relevant team member as a reviewer(Reviewer will manily fall for app maintainer if necessary).
-   If urgent or blocking others, use tags like `priority`, `urgent`, etc.

----------

### **10. Follow Coding Standards and Naming Conventions**

-   Stick to the project’s established code structure, formatting, and naming guidelines.
-   Avoid hardcoding values (e.g., magic numbers, hardcoded tax codes). Sometimes we do this when we are yet to receive data.
-   Use translations (`frappe._()`) for labels if they are shown to end users.

----------

### **11. Use Draft PRs When Work is In Progress**

-   If you're not ready for a review but want to share progress, open a **draft PR**.
-   Convert it to a normal PR once the work is complete and tested.
----------

### **12. Consider Backward Compatibility**

When modifying or deprecating existing functionality:

-   Ensure changes are **backward compatible** where possible.
    
-   If breaking changes are unavoidable, communicate clearly in the PR description and changelog.
    

----------

By following these practices, we ensure:

-   Faster and safer code reviews.
    
-   Fewer merge issues.
    
-   A cleaner Git history.
    
-   Higher quality releases with fewer rollbacks.