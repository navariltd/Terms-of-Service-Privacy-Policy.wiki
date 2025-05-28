After deploying an app to a staging or production environment, managing updates efficiently is essential for maintaining stability and allowing smooth collaboration. Here are the two recommended approaches for handling updates and changes effectively:

### 1. Using a Feature Branch from Develop

In a collaborative setup, always work on a separate feature branch off the main `develop` branch. This isolates changes and ensures stability in both `main` and `develop`.

-   **Create a Feature Branch**: For each feature or fix, create a new branch off `develop` (e.g., `feature/add-authentication` or `fix/login-issue`). This isolates your work from the main development branch, minimizing conflicts and keeping the `develop` branch stable.
    
-   **Push Changes Regularly**: Commit and push changes to your feature branch. This allows you to track progress and create a version history without impacting others’ work.
    
-   **Open a Pull Request (PR) to Develop**: When your work is complete, open a PR to merge your feature branch into `develop`. This allows for code review, testing, and discussion, ensuring the change is high-quality and aligns with project standards.
    
-   **Code Review and Approval**: Use the PR process to gather feedback and conduct tests. Only after review and approval should the changes be merged into `develop`(We do skip this if you are an internal developer, but for all external contributions, we have to rerview).
    
-   **Merge and Cleanup**: Once the PR is approved, merge the feature branch into `develop` and delete the feature branch to keep the repository organized.
    

**Benefits of Using Feature Branches**:
> 
> -   Allows isolation of work, minimizing conflicts with ongoing development.
> -   Enables structured code reviews and collaborative feedback.
> -   Ensures the `develop` branch remains stable for larger team testing.

### 2. Forking the Repository for External Contributions

For external collaborations or open-source projects, forking provides an isolated environment for development without affecting the main repository directly.

-   **Fork the Repository**: Create a personal fork of the main repository, allowing you to work independently without access to the main repository’s `develop` or `main` branches.
    
-   **Use the Develop Branch on Forked Repository**: Within your forked repository, use the `develop` branch as your base for any changes. Push all changes directly to `develop` in your forked repo.
    
-   **Open a Pull Request (PR) to the Main Repository’s Develop Branch**: Once you’re ready to propose your changes, create a PR from the `develop` branch in your forked repository to the main repository’s `develop` branch. This lets maintainers review and approve contributions without direct access to the primary codebase.
    
-   **Sync Regularly with the Main Repository**: Periodically pull updates from the main repository’s `develop` branch into your fork. This keeps your fork up-to-date and reduces conflicts during the PR process.
    

**Benefits of Forking**:
> -   Allows independent development without impacting the main repository.
> -   Simplifies the contribution process through PRs to the main `develop` branch.
> -   Keeps the main project secure by isolating external contributions.

### Why This Process Matters

Following this structured approach helps:

-   **Maintain Stability**: Feature branches and forks ensure that `develop` and `main` branches stay production-ready.
-   **Facilitate Collaboration**: PRs allow for thorough code review, testing, and feedback, ensuring high code quality.
-   **Enable Easy Rollbacks**: Clear version control and feature isolation make it easy to revert changes if issues arise.

By adhering to these guidelines, you’ll reduce deployment risks, streamline team collaboration, and ensure a reliable development process as the app grows and evolves.