# Webex Calling using Mobile SDKs

Webex Calling is a cloud-based phone system offered as part of Webex by Cisco that enables users to make and receive calls. With the new webex mobile SDK it is now possible to add calling capabilities to your own app. 

This feature is available in SDK version 3.8.0 as a beta release for limited audience.

## License requirements
A Webex Calling Professional license is required for using webex calling features in the mobile SDK. Please contact sales at https://pricing.webex.com/in/en/ or our support team at https://developer.webex.com/support for more information.

## Prerequisites
Make sure you meet the following prerequisites before using the SDK calling features:
* Register an app in the Developer Portal as described in the following [link](https://github.com/webex/webex-android-sdk/wiki/App-Registration-for-Mobile-SDK-3.x).
* Follow the steps to integrate the SDK into your Android app as described in the following [link](https://github.com/webex/webex-android-sdk/wiki/Integrating-SDK-with-App).
* For Webex Mobile SDK initialization and OAuth-based login configuration, refer to the first example in this [link](https://github.com/webex/webex-android-sdk/wiki/Basic-Usage). 
* Incoming calls for Webex Calling are handled using APNS (Apple Push Notification Service) for iOS and FCM (Firebase Cloud Messaging) for Android. The APNS .p8 file and/or FCM server key from Firebase console, as well as the app ID, and the key ID (iOS only) need to be shared with the Webex developer support team so that the app can be provisioned on the backend.

## Basic usage guide

### 1. Registering for callbacks
To be able to make and receive calls, the phone services needs to be ready. Once a user successfully signs into Webex, the authentication for Webex calling phone services happens in the background using the Single Sign On (SSO) mechanism. To know when the phone servivces are ready, an application can register the `WebexUCLoginDelegate` as given below. The `onUCServerConnectionStateChanged` callback in the delegate provides the phone services connection status as `UCLoginServerConnectionStatus.Connected` when it's ready for use.
    
```kotlin
    private class UCDelegate() : WebexUCLoginDelegate{

        override fun hideUCSSOBrowser() {
            super.hideUCSSOBrowser()
        }

        override fun loadUCSSOViewInBackground(ssoUrl: String) {
            super.loadUCSSOViewInBackground(ssoUrl)
        }

        override fun onUCLoggedIn() {
            super.onUCLoggedIn()
        }

        override fun onUCLoginFailed() {
            super.onUCLoginFailed()
        }

        override fun onUCSSOLoginFailed(failureReason: UCSSOFailureReason) {
            super.onUCSSOLoginFailed(failureReason)
        }

        override fun onUCServerConnectionStateChanged(status: UCLoginServerConnectionStatus, failureReason: PhoneServiceRegistrationFailureReason) {
            super.onUCServerConnectionStateChanged(status, failureReason)
            
            // UCLoginServerConnectionStatus indicates phone services connection status
        }

        override fun showUCNonSSOLoginView() {
            super.showUCNonSSOLoginView()
        }

        override fun showUCSSOBrowser() {
            super.showUCSSOBrowser()
        }
    }

    ...
    webex?.delegate = UCDelegate()
    ...

```
### 2. Query phone services status
To query the current phone services status use the following API:

```kotlin
    var phoneServicesStatus = webex.getUCServerConnectionStatus()
    if (phoneServicesStatus == UCLoginServerConnectionStatus.Connected) {
            // Indicates that phone services are ready
        }
```

### 3. Place an outgoing call
Once the phone services are ready, an outgoing call can be placed to any Webex calling or PSTN number. Once you're successfully connected to phone services, You can start making calls using the `webex.phone.dialPhoneNumber()` api. This api should be used to dial **only phone numbers**. Incase of meeting links, spaces, meeting numbers, sip uris and email addresses, you can use the regular `webex.phone.dial()` api. If you use `webex.phone.dialPhoneNumber()`to dial anything other than phone numbers, you will get a call failure with **INVALID_API_ERROR**.
Typically, an application displays a dial pad UI to capture the phone number entered by a user. That phone number is then passed to the `webex.phone.dialPhoneNumber()` API. The dial API, if successful, provides a `Call` object. Use the `Call` object for further actions such as hangup, hold/resume, merge, transfer and many more. There are also certain call events that are emitted during the call for which an observer can be set:

```kotlin
    val mediaOption = MediaOption.audioOnly()
    webex.phone.dialPhoneNumber("+1800123456", mediaOption, CompletionHandler { result ->
        if (result.isSuccessful) {
            // Dial api is successful. result.data is the Call object
            // Store this call object for further actions
            val call = result.data
            call?.setObserver(object : CallObserver {
                override fun onConnected(call: Call?) {
                    super.onConnected(call)
                }

                override fun onDisconnected(event: CallObserver.CallDisconnectedEvent?) {
                    super.onDisconnected(event)
                }

                override fun onRinging(call: Call?) {
                    super.onRinging(call)
                }
            })
        } else {
            // Dial failed, result.error an instance of WebexError.ErrorCode that has details on the error
        }
    })
```
 ```kotlin 
    val mediaOption = MediaOption.audioOnly()
    webex.phone.dial("taxi_driver@example.com", mediaOption, CompletionHandler { result ->
        if (result.isSuccessful) {
            // Call started successfully, result.data gives you a Call object
        } else {
            // Call failed, result.error gives you the error code. The error code will be an instance of WebexError.ErrorCode
        }
    })
```
**NOTE:** The ```dialPhoneNumber``` API is available from v3.9.2 onwards

### 4. Mute or unmute a call
To mute a call:
```kotlin
    call?.setSendingAudio(false)
```
To unmute a call:
```kotlin
    call?.setSendingAudio(true) 
```

### 5. Hold or resume a call
To hold a call:
```kotlin
    call?.holdCall(true) 
```
To resume a call:
```kotlin
    call?.holdCall(false)
```
To query the hold status of a call:
```kotlin
    var isOnHold = call?.isOnHold() : false
```

### 6. Add a participant to a call

To add a participant to a call
1. Put current active call on hold
```kotlin
    oldCall?.holdCall(true)
```
2. Start a call with new participant's number that can be merged later. Application needs to show a dial pad and capture the new participant's number.
```kotlin
    call?.startAssociatedCall("+1800123457", associationType = CallAssociationType.Merge, audioCall = true, CompletionHandler { result ->
            if (result.isSuccessful) {
                // Call association is successful, result.data gives new Call object
                val newCall: Call? = result.data
                // Store this call object
            } else {
                // Call association failed
            }
        })
```
3. Merge old call with new one
```kotlin
    // Merge call
    newCall?.mergeCalls(oldCall.getCallId())
```

### 7. Assisted transfers

Suppose there is an ongoing call between user A and user B. User A wants to connect with user C and transfer the call so that user B and user C remain in the call while user A drops from the call after call gets connected. This type of transfer is called an assisted transfer. Initiate an assisted transfer using the same `call?.startAssociatedCall` APIs.
1. Put current active call on hold
```kotlin
    oldCall?.holdCall(true)
```
2. Start a call with new participant's number that can be transferred later. Application needs to show a dial pad and capture the new participant's number.
```kotlin
    call?.startAssociatedCall("+1800123457", associationType = CallAssociationType.Transfer, audioCall = true, CompletionHandler { result ->
        if (result.isSuccessful) {
            // Call association is successful, result.data gives new Call object
            val newCall: Call? = result.data
            // Store this call object
        } else {
            // Call association failed
        }
    }) 
```
3. Transfer the call to new participant
```kotlin
    // Transfer call
    oldCall?.transferCall(newCall.getCallId())
```

### 8. Direct transfers
There is also an option to blindly transfer a call to another participant without the call being established with new participant. This type of transfer is called a direct transfer. The application needs to capture the new number from the user and call the direct transfer API.
```kotlin
    call?.directTransferCall(toPhoneNumber, CompletionHandler { result ->
        if (result.isSuccessful) {
            // Direct transfer  is successful
        } else {
            // Direct transfer failed
        }
    })
```

### 9. End a call

To end a call, `call.hangup` can be used. A call must be connected before it can be hanged up.
```kotlin
    call?.hangup(CompletionHandler { result ->
            if (result.isSuccessful) {
                // Call end successful
            } else {
                // Call end failed
            }
        })
```

## Incoming call handling

Webex calling for incoming calls is designed to be delivered using APNS or FCM push channels on mobile devices (iOS and Android respectively). This enables the app to retrieve incoming calls when the app is in the foreground, background, or killed state. The following diagram gives an overview on how incoming call notifications are delivered:
<img width="1325" alt="wxc_incoming_call" src="https://user-images.githubusercontent.com/119413473/214503794-f9a5aea4-1f6c-4f9a-8afb-0d5e471c9567.png">

As shown in above diagram, an application needs to use the APIs provided by SDK to set push tokens, process push messages, and receive call notification.

**NOTE:** To setup Firebase Cloud Messaging for your Android app refer to the following [link](https://firebase.google.com/docs/cloud-messaging/android/client).

1. On successful login or whenever application receives new device token, device token needs to be set using `webex.phone.setPushTokens` API.
    ```kotlin
        FirebaseMessaging.getInstance().token
                .addOnCompleteListener(object : OnCompleteListener<String?> {
                    override fun onComplete(task: Task<String?>) {
                        if (!task.isSuccessful) {
                            Log.w(tag, "Fetching FCM registration token failed", task.exception)
                            return
                        }
                        // Get new FCM registration token
                        val token: String? = task.result
                        FirebaseInstallations.getInstance().id.addOnCompleteListener(object : OnCompleteListener<String?> {
                            override fun onComplete(task: Task<String?>) {
                                if (!task.isSuccessful) {
                                    Log.w(tag, "Fetching FCM registration id failed", task.exception)
                                    return
                                }
                                val id = task.result
                                if(!id.isNullOrEmpty() && !token.isNullOrEmpty()){
                                    // SDK API
                                    // Package name of application, FirebaseInstallation Id and device token is sent as params
                                    webex.phone.setPushTokens(packagename, id, token)
                                }
                            }
                        })
                    }
                })
    ```

2. The Webex incoming call payload is of type data message with custom keys. These are delivered to the `FirebaseMessagingService` class `onMessageReceived` function implemented by the application. Once the message is received it needs to be set towards SDK for processing. The application needs to check if the webex SDK is initialized and authorization is successful, and also set an incoming call listener before processing the message.
    ```kotlin
        val authorised = webex.authenticator?.isAuthorized()
        if (authorised == true) { // SDK is initialized and authorized
            processPushMessageInternal(fcmDataPayload) {
                if (it.isSuccessful && it.data == PushNotificationResult.NoError) {
                    // Successfully sent payload to SDK
                }
            }
        } else { // SDK is not initialized. Application might have been in killed state
            webex.initialize {
                if (webex.authenticator?.isAuthorized() == true) {
                    processPushMessageInternal(fcmDataPayload) {
                        if (it.isSuccessful && it.data == PushNotificationResult.NoError) {
                            // Successfully sent payload to SDK
                        }
                    }
                }
            }
        }
    ```
    ```kotlin

        private fun processPushMessageInternal(msg :String, handler: CompletionHandler<PushNotificationResult>) {
            // SDK API
            webex.phone.setIncomingCallListener(object : Phone.IncomingCallListener {
                override fun onIncomingCall(call: Call?) {
                    // Using this call object, call can be answered 
                }
            })

            // SDK API to process push message
            webex.phone.processPushNotification(msg) {
                if (it.isSuccessful) {
                    // Successfully sent payload to SDK
                    if (it.data == PushNotificationResult.NoError) {
                        handler.onComplete(ResultImpl.success(PushNotificationResult.NoError))
                    }
                    else {
                        // Handle error 
                    }
                }
            }
        }
    ```
    The application will receive a incoming `Call` object in the observer `Phone.IncomingCallListener` set towards the SDK using `webex.phone.setIncomingCallListener`.

3. The call can be answered using `answer` API.
    ```kotlin
        call?.answer(MediaOption.audioOnly(), CompletionHandler {
                if (it.isSuccessful){
                    // ...
                }
            })
    ```

4. An incoming call can be declined using `reject` API.
    ```kotlin
        call.reject { result ->
            if (result.isSuccessful) {
                // rejectCall successful
            } else {
                // rejectCall failed 
            }
        }
    ```
### Incoming call push events

The following push events are sent from the Webex Calling Server. The type of message is denoted in the `type` field of the payload:
1. `NewCall` - Indicates a new incoming call 
2. `CallUpd` - Possible values for `reason`:
    a. `call_answered_alt_location` - Call was answered on another location by a user.
    b. `abandoned` -  Call was terminated by the caller.
    c. `ring_no_answer` - Call was redirected to service like Voice messaging.
3. `Dereg` - Possible values for `reason`:
    a. `DeviceTokenLimitExceeded` - Indicates that maximum count of Push registrations has been reached and the oldest device registration belonging to this device is removed.
    b. `RegistrationFailed` - Indicates a Push registration failure.
4. `MWI` - Indicates a voicemail update.
5. `RngSplsh` - Indicates an incoming call is being redirected because modes like DND is set.

You can set  a Call observer to get certain call state changes.
```kotlin
    call?.setObserver(object : CallObserver {
        override fun onConnected(call: Call?) {
            // Indicates call is successfully established
        }

        override fun onDisconnected(event: CallObserver.CallDisconnectedEvent?) {
            // Indicates call is disconnected
        }

        override fun onRinging(call: Call?) {
            // Indicates call is placed and is in ringing state
        }
    })
```
A few key events are:
1. `onRinging` : Indicates that a call is placed and the remote participant's device is in the ringing state. An application can play a ring tone here.
2. `onConnected` : Indicates that a call is successfully established. If a ring tone was playing, the application can stop it with this event. An application can show an appropriate in-call UI.
3. `onDisconnected` : Indicates call is disconnected. The CallDisconnectedEvent event param has a `call` object of the disconnected call. This event is also notified if the call is answered on a different device by the same user or by a different user belonging to same hunt group. In such cases, if the incoming call notification is shown by the application then it needs to be dismissed.


Incoming call sequence diagram:

<img width="549" alt="fcm_sequence_diagram" src="https://user-images.githubusercontent.com/119413473/214503969-80856148-0cf2-4dfe-90d4-1bac69787edd.png">

## Phone services sign in/sign out APIs
Applications can sign out of only Webex calling phone services to stop receiving and making calls while users are still able to use other functionality such as messaging and meeting.

### 1. Sign out of phone services
To sign out of phone services:
```kotlin
    webex.phone.disconnectPhoneServices{ result ->
        if (result.isSuccessful) {
            // Indicates API call is successful
        }else{
            // Indicates API call failed
        }
    }
```
**NOTE:** The actual phone service status is notified in `onUCServerConnectionStateChanged` callback.

### 2. Sign in of phone services
To sign in to phone services:
```kotlin
    webex.phone.connectPhoneServices{ result ->
        if (result.isSuccessful) {
            // Indicates API call is successful
        }else{
            // Indicates API call failed
        }
    }
```
**NOTE:** The actual phone service status is notified in `onUCServerConnectionStateChanged` callback.


## Get the calling type of a user
The SDK supports different types of calling like CUCM and WebexCalling. A user can be associated with at most one calling type.
The following API can be used to check the user's calling type, in this case, WebexCalling.
```kotlin
    if(webex.phone.getCallingType() == Phone.CallingType.WebexCalling){
        // Indicates Webex Calling is supported for signed in user
    }
```