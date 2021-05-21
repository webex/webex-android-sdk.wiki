# CUCM Usage Guide v3
Using the Cisco Webex Android SDK v3, you can make, receive, transfer and merge CUCM calls.

## Usage

1. Check if you're already logged into CUCM
    ```kotlin
    val isUCLoggedIn = webex.isUCLoggedIn()
    if(isUCLoggedIn) {
        // Already logged in to the CUCM service.
    } else {
        // You are not logged into CUCM service
    }
    ```

2. If you're not logged in, you can start the login process by providing the UC domain/server Url from the user and invoking the below method. Note: Provide only either a domain or a server, but not both.

    ```kotlin
    webex.setUCDomainServerUrl(ucDomain = "cucm.example.com", serverUrl = "cucmserver.example.com")
    ```

3. Webex SDK exposes an interface called WebexUCLoginDelegate. Developers should implement this interface to listen to async CUCM callbacks like login status change, server connection status change, etc.
For example :
    ```kotlin
    class HomeActivity : WebexUCLoginDelegate {
        // Callbacks
        override fun onUCLoggedIn() {
            // cucm login attempt was successful
        }

        override fun onUCLoginFailed() {
            // CUCM login attempt failed
        }

        override fun showUCSSOLoginView(ssoUrl: String) {
            // If your CUCM server supports SSO based sign in, you'll need to open a webview using `UCSSOWebViewAuthenticator.launchWebView` helper like below
            UCSSOWebViewAuthenticator.launchWebView(webviewInstance, it.second, CompletionHandler { result ->
                if (result.isSuccessful) {
                    // CUCM login attempt was successful
                } else {
                    // CUCM login attempt failed
                }
            })
        }

        override fun showUCNonSSOLoginView() {
                // This method will be invoked if your CUCM server requires a non-sso(username/password) flow
            // You should collect the username / password from user and call the below method 
            webex.setCUCMCredential(username = "user@example.com", password = "SuperSecret")
        }

        override fun onUCServerConnectionStateChanged(status: UCLoginServerConnectionStatus, failureReason: PhoneServiceRegistrationFailureReason) {
            if (status == UCLoginServerConnectionStatus.Connected) {
                // CUCM server connection success
            }
        }
    }
    ```

4. Once you're successfully logged in, You can start making calls as usual using either a PSTN numner or a sip uri using the regular `webex.phone.dial()` api e.g:
    ```kotlin 
    val mediaOption = MediaOption.audioOnly()
    webex.phone.dial("+1800123456", mediaOption, CompletionHandler { result ->
        if (result.isSuccessful) {
            // Call started successfully, result.data gives you a Call object
        } else {
            // Call failed, result.error gives you the error code. The error code will be an instance of WebexError.ErrorCode
        }
    })
    ```

5. Once you have an instance of a CUCM call object, you can perform actions like transfer or merge with another call. But before that, you need first hold the current ongoing call and then associate the call with a new call. The `Call` interface provides method `holdCall` and `startAssociatedCall` for holding the current call and for associating with a new call respectively.
    ```kotlin
    // Hold current ongoing call before associating to another call
    call?.holdCall(true)
    call?.startAssociatedCall("+1800123457", associationType = CallAssociationType.Transfer, audioCall = true, CompletionHandler { result ->
            if (result.isSuccessful) {
                // Call association is successful, result.data gives new Call object
                val newCall: Call? = result.data
                // Transfer call
                call?.transferCall(newCall?.getCallId())
            } else {
                // Call association failed
            }
        })
    ```        

6. Merge current call with a new call
    ```kotlin
    // Hold current ongoing call before associating to another call
    call?.holdCall(true)
    // start a new call that can be merged later to the previous call
    call?.startAssociatedCall("+1800123457", associationType = CallAssociationType.Merge, audioCall = true, CompletionHandler { result ->
        if (result.isSuccessful) {
            // Call association is successful, result.data gives new Call object
            val newCall: Call? = result.data
            // Merge call
            call?.mergeCalls(newCall?.getCallId())
        } else {
            // Call association failed
        }
    })
    ```

7. To log out from CUCM services, you have to log out from Webex services itself. Call the `deauthorize` method of the `Authenticator` class and pass in a completion handler object.
    ```kotlin
    webex.authenticator?.deauthorize(CompletionHandler { result ->
        if (result.isSuccessful) {
            // You have been logged out of CUCM and webex services successfully
        } else {
            // Logout failed, result.error?.errorMessage gives you the error message.
        }
    })
    ```

## CUCM CALL NOTIFICATIONS: 

For CUCM incoming call notifications, please visit [App Registration For Mobile SDK v3](https://github.com/webex/webex-android-sdk/wiki/App-Registration-for-Mobile-SDK-v3-)
