# Syncing Spaces API's
Syncing Spaces API's can be used to show loading indicator or wait till syncing is completed after login. These API's are available from v3.8.0 onwards

# Syncing Spaces API Examples
1. Registering a onInitialSpacesSyncCompleted listener 

    ```kotlin
    webex.spaces.setOnInitialSpacesSyncCompletedListener() { 
        // Spaces sync completed 
    }
    ```

2. Registering a onSyncingSpacesStatusChanged listener

    ```kotlin
     webex.spaces.setOnSpaceSyncingStatusChangedListener() { isSpacesSyncInProgress in
        // true if Spaces Sync is InProgress
        // false if Spaces Sync is completed
     }
    ```
3. Getting isSpacesSyncCompleted status

    ```kotlin
     webex.spaces.isSpacesSyncCompleted()
     // returns true if Spaces Sync is completed
     // returns false if Spaces Sync is InProgress
    ```