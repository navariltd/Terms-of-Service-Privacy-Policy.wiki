This wiki provides an organizational framework for developing applications within Navari. Following these guidelines will help maintain consistency across projects, making it easier for developers, new hires, and third-party contributors to navigate and understand our codebase. The structure outlined below is especially useful for larger applications but can be adapted to fit smaller projects as needed.

Each folder within the project structure serves a specific purpose, and our standardized layout makes it easier to manage code dependencies, organize assets, and streamline future updates.

### Folder Structure

1.  **`api_classes/`**
    
    -   **Purpose**: This folder contains all the API-related files, each handling a specific API endpoint or set of endpoints.
    -   **Structure**: Each API should have a dedicated file to maintain separation of concerns. For example, files could be named `user_api.py`, `inventory_api.py`, etc.
    -   **Best Practices**: Clearly document each endpoint’s purpose, parameters, and responses. Ensure robust error handling and validation within each API function.
    -   **Example Usage**: Organize this folder based on API functions or services (e.g., authentication, CRUD operations, external integrations).
2.  **`client_scripts/`**
    
    -   **Purpose**: Manages all client-side JavaScript files that handle interactions on the frontend, including custom forms and client event scripts.
    -   **Placement**: This can be kept in a dedicated `client_scripts` folder or moved to the `public/` folder if organizing other frontend assets there.
    -   **Best Practices**: Separate logic by functionality. For instance, if certain scripts are specifically for forms or validations, consider structuring subfolders (e.g., `form_scripts`, `event_scripts`).
    -   **Example Usage**: Use for form validations, AJAX requests, and other frontend tasks specific to the user interface.
3.  **`data/`**
    
    -   **Purpose**: Contains functions for handling and structuring data payloads, including data manipulation, response formatting, and structure transformations.
    -   **Best Practices**: Place reusable functions here that manage how data is fetched, transformed, and sent. Avoid business logic here; keep it specific to data handling.
    -   **Example Usage**: If building a report, you might have functions that gather, format, and filter data in this folder.
4.  **`doctype/`**
    
    -   **Purpose**: This folder contains custom doctypes, each defined in its own subfolder. Within each doctype folder, add files for custom forms, views, and controllers specific to that doctype.
    -   **Structure**: Organize files based on each doctype, such as `customer`, `product`, etc., to keep related data, forms, and controllers in one place.
    -   **Best Practices**: Maintain strict versioning and backward compatibility here, as doctypes often require updates over time.
    -   **Example Usage**: Create folders like `doctype/customer/` or `doctype/invoice/`, which hold code for custom forms, views, and event handlers specific to each doctype.
5.  **`overrides/`**
    
    -   **Purpose**: Houses overrides for standard doctypes where we need to extend or alter default behavior.
    -   **Best Practices**: Document each override carefully, explaining why and how it deviates from the standard behavior.
    -   **Example Usage**: Override the standard `Sales Invoice` doctype for custom field validations or calculated fields.
6.  **`utils/`**
    
    -   **Purpose**: Contains utility and helper functions, such as validators, converters, and formatting functions, that can be reused across the app.
    -   **Best Practices**: Keep this folder general-purpose, with only broadly applicable functions. Avoid including API-specific functions here.
    -   **Example Usage**: Validators (e.g., email or phone number validation) and formatters (e.g., date format conversions) would go here.
7.  **`setup/`**
    
    -   **Purpose**: Manages installation and initialization scripts that need to be run before or after the app installation.
    -   **Best Practices**: Keep install scripts organized and modular. Include only essential tasks that ensure the app is functional upon installation.
    -   **Example Usage**: This might include setting up default values, permissions, or configuration options that the app requires to run.
8.  **`background_task/`**
    
    -   **Purpose**: Contains scheduled tasks and background processes. This could involve cron jobs, task queues, or batch processing functions.
    -   **Best Practices**: Ensure that background tasks are modular and have minimal dependencies. Each task should handle errors and retries gracefully.
    -   **Example Usage**: Schedule regular data syncs or reporting tasks here, such as syncing with an external database every hour.

### General Best Practices
-   **Modularity**: Avoid tightly coupling functions or classes, allowing each component to be easily reused or replaced.
-   **Error Handling**: Implement robust error handling, especially in `api_classes`, `background_task`, and `overrides`, to prevent runtime issues from propagating.
-   **Testing**: Include unit tests for each major component. Focus on testing data transformations, validations, and API endpoint responses.