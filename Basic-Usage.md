To use the SDK, you will need Cisco Webex integration credentials. If you do not already have a Cisco Webex account, visit the [Cisco Webex for Developers portal](https://developer.webex.com/) to create your account and [register an integration](https://developer.webex.com/docs/integrations#registering-your-integration). Your app will need to authenticate users via an [OAuth](https://oauth.net/) grant flow for existing Cisco Webex users or a [JSON Web Token](https://jwt.io/) for guest users without a Cisco Webex account.

See the [Android SDK area](https://developer.webex.com/meeting/docs/sdks/android-sdk-overview) of the Cisco Webex for Developers site for more information about this SDK.

### Examples

Here are some examples of how to use the Android SDK in your app.

1. Create a new `Webex` instance using Webex ID authentication ([OAuth](https://oauth.net/)-based):

    ```kotlin
    val clientId: String = "YOUR_CLIENT_ID"
    val clientSecret: String = "YOUR_CLIENT_SECRET"
    val redirectUri: String = "https://webexdemoapp.com"
    val scope: String = "spark:all"
    val email = "EMAIL_ID_OF_END_USER" // Get email id from end user

    val authenticator: OAuthWebViewAuthenticator = OAuthWebViewAuthenticator(clientId, clientSecret, scope, redirectUri, email)
    val webex = Webex(application, authenticator)
    webex.enableConsoleLogger(true)
    webex.setLogLevel(LogLevel.VERBOSE) // Highly recommended to make this end-user configurable incase you need to get detailed logs.

    webex.initialize(CompletionHandler { result ->
        if (result.error == null) {
            //already authorised
        } else {
            authenticator.authorize(loginWebview, CompletionHandler { result ->
                    if (result.error != null) {
                        //Handle the error
                    }else{
                        //Authorization Successful
                        webex.spaces.setOnInitialSpacesSyncCompletedListener( CompletionHandler { result->
                            if(result.isSuccessful){
                               //Initial Sync successful
                            } 
                        }
                    }
                })
        }
    })
    ```

2. Create a new `Webex` instance using JWT authentication

    ```kotlin
    val token: String = "jwt_token"
    val authenticator: JWTAuthenticator = JWTAuthenticator()
    val webex = Webex(application, authenticator)
    webex.initialize(CompletionHandler { result ->
        if (result.error == null) {
            //already authorised
        } else {
            authenticator.authorize(token, CompletionHandler { result ->
                    if (result.error != null) {
                        //Handle the error
                    }else{
                        //Authorization Successful
                        webex.spaces.setOnInitialSpacesSyncCompletedListener( CompletionHandler { result->
                            if(result.isSuccessful){
                                //Initial Sync successful
                            } 
                        }
                    }
                })
        }
    })
    ```

3. Create a new `Webex` instance using access token authentication

   ```kotlin
    val token: String = "<your-access-token>"
    val expiryInSeconds = 60      //expiry time in seconds
    val authenticator: TokenAuthenticator = TokenAuthenticator()
    val webex = Webex(application, authenticator)
    webex.initialize(CompletionHandler { result ->
        if (result.error == null) {
            //already authorised
        } else {
            authenticator.authorize(token, expiryInSeconds, CompletionHandler { result ->
                    if (result.error != null) {
                        //Handle the error
                    }else{
                        //Authorization successful
                        webex.spaces.setOnInitialSpacesSyncCompletedListener( CompletionHandler { result->
                            if(result.isSuccessful){
                                ///Initial Sync successful
                            } 
                        }
                    }
                })
        }
    })
    ```
4. Extend the WebexAuthDelegate interface to receive all authentication-related event callbacks.

    ```kotlin
    interface WebexAuthDelegate {
        /**
        * This will notify when user is logged out and re login is required
        */
        fun onReLoginRequired() {}
    }
    ```
    Example usage:
    ```kotlin
    class SomeClass : WebexAuthDelegate {
        ...
        override onReLoginRequired() {
            // Handle signout and perform any cleanup if required.
        }
        ...
    }
    ```


5. Create a new Cisco Webex space, add users to the space, and send a message:

    ```kotlin
    // Create a Cisco Webex space:
    webex.spaces.create("Hello World", null, CompletionHandler<Space?> { result ->
        if (result.isSuccessful) {
            val space = result.data
        } else {
            val error= result.error
        }
    })

    // Add a user to a space:
    webex.memberships.create("spaceId", null, "person@example.com", true, CompletionHandler<Membership?> { result ->
        if (result.isSuccessful) {
            val space = result.data
        } else {
            val error= result.error
        }
    })

    // Send a message to a space:
    webex.messages.postToSpace("spaceId", Message.Text.plain("Hello"), null, null, CompletionHandler<Message> { result ->
        if(result != null && result.isSuccessful){
            val message = result.data
        }
    })
    ```

6. Make an outgoing call:

    Use the `webex.phone.dialPhoneNumber()` api to dial phone numbers. Incase of meeting links, meeting ids, spaces(only 1:1 spaces), meeting numbers, sip uris and email addresses, you can use the regular `webex.phone.dial()` api. If you use `webex.phone.dialPhoneNumber()`to dial anything other than phone numbers, you will get a call failure with **INVALID_API_ERROR**. e.g:

    ```kotlin 
        val mediaOption = MediaOption.audioOnly()
        webex.phone.dialPhoneNumber("+1800123456", mediaOption, CompletionHandler { result ->
            if (result.isSuccessful) {
                // Call started successfully, result.data gives you a Call object
            } else {
                // Call failed, result.error gives you the error code. The error code will be an instance of WebexError.ErrorCode
            }
        })
    ```

    ```kotlin
    webex.phone.dial("person@example.com", MediaOption.audioVideo(local, remote), CompletionHandler {
        val call = it.data
        call?.setObserver(object : CallObserver {
            override fun onConnected(call: Call?) {
                super.onConnected(call)
            }

            override fun onDisconnected(event: CallDisconnectedEvent?) {
                super.onDisconnected(event)
            }

            override fun onFailed(call: Call?) {
                super.onFailed(call)
            }
        })
    })
    ```
**NOTE:** The ```dialPhoneNumber``` API is available from v3.9.2 onwards

7. Receive a call:

    ```kotlin
    webex.phone.setIncomingCallListener(object : Phone.IncomingCallListener {
        override fun onIncomingCall(call: Call?) {
            call?.answer(MediaOption.audioOnly(), CompletionHandler {
                if (it.isSuccessful){
                    // ...
                }
            })
        }
    })
    ```

8. Make a space call:

    ```kotlin
    webex.phone().dial(spaceId, MediaOption.audioVideoSharing(Pair(localView,remoteView), screenShareView), CompletionHandler { result ->
        if (result.isSuccessful) {
            result.data?.let { _call ->
                // Space call connected. Set observer to listen for call events
                call.setObserver(object : CallObserver {
                    override fun onConnected(call: Call?) {
                    }

                    override fun onRinging(call: Call?) {
                    }

                    override fun onWaiting(call: Call?, reason: Call.WaitReason?) {
                    }

                    override fun onDisconnected(event: CallObserver.CallDisconnectedEvent?) {
                    }

                    override fun onInfoChanged(call: Call?) {
                    }

                    override fun onMediaChanged(event: CallObserver.MediaChangedEvent?) {
                    }

                    override fun onCallMembershipChanged(event: CallObserver.CallMembershipChangedEvent?) {
                    }

                    override fun onScheduleChanged(call: Call?) {
                    }
   
                    override fun onCallHoldStateChanged(call: Call?, holdResumeInfo: HoldResumeInfo) {
                    }
                })
            }
        } else {
            result.error?.let { errorCode ->
                // Error in space call
            }
        }
    });
    ```
**NOTE:** Creating an instant meeting by dialing into a space is deprecated. A meeting can be created using the meetings endpoint and can be joined in SDK client using the meeting link or meeting ID.

9. Screen sharing:

    ```kotlin
    webex.phone.dial("spaceId", MediaOption.audioVideoSharing(Pair(localView, remoteView), screenShareView), CompletionHandler {
        if(it.isSuccessful){
            val call = it.data
            call?.setObserver(object :CallObserver{
                override fun onConnected(call: Call?) {
                    super.onConnected(call)
                }

                // ...

                override fun onMediaChanged(event: CallObserver.MediaChangedEvent?) {
                    event?.let { _event ->
                        val _call = _event.getCall()
                        when (_event) {
                            is CallObserver.RemoteSendingSharingEvent -> {
                                if (_event.isSending()) {
                                    _call?.setSharingRenderView(screenShareView)
                                } else {
                                    _call??.setSharingRenderView(null)
                                }
                            }
                        }
                    }
                }
            })
        } else {
            val error = it.error
        }
    })
    ```
10.  Start/stop sharing screen:

    ```kotlin
    call.startSharing(CompletionHandler {
       if (it.isSuccessful){
          // ...
       }
    })
    call.stopSharing(CompletionHandler {
       if (it.isSuccessful){
          // ...
       }
    })
    ```

11. Post a message

    ```kotlin
    webex.messages.post(targetId, Message.draft(Message.Text.markdown("**Hello**", null, null)).addAttachments(localFile), CompletionHandler { result ->
        if (result.isSuccessful) {
            //message sent success
        } else {
            val error = result.error
            //message sent failed
        }
    })
    ```

12. Post a threaded message

    ```kotlin
    webex.messages.post(targetId, Message.draft(Message.Text.markdown("**Hello**", null, null))
    .addAttachments(localFile)
    .setParent(parentMessage),
    CompletionHandler { result ->
        if (result.isSuccessful) {
            //message sent success
        } else {
            val error = result.error
            //message sent failed
        }
    })
    ```

13. Set MessageObserver to receive messaging events
    ```kotlin
    webex.messages.setMessageObserver(object : MessageObserver {
        override fun onEvent(event: MessageObserver.MessageEvent) {
            when (event) {
                is MessageObserver.MessageReceived -> {
                    val message = event.getMessage()
                    if (message?.getParentId() != null) {
                        // Threaded message
                    }
                }
                is MessageObserver.MessageDeleted -> {
                    // message deleted
                }
                is MessageObserver.MessageFileThumbnailsUpdated -> {
                    // thumbnails updated for files
                }
                is MessageObserver.MessageEdited -> {
                    // message edited successfully. event.getMessage() returns the edited message.
                }
            }
        }
    })
    ```

14. Send Read Receipts

    ```kotlin
     //Mark all existing messages in space as read
     webex.messages.markAsRead(spaceId)

     //Mark existing message before pointed message(include) in space as read
     webex.message.markAsRead(spaceId, messageId)

     //Mark existing message before pointed message(include) in space as read with a completion handler
     webex.message.markAsRead(spaceId, messageId, CompletionHandler { result ->
        if (result.isSuccessful) {
            // Success
        } else {
            // Failure
        }
    })
    ```

15. Get read status of a space

    ```kotlin
    webex.spaces.getWithReadStatus(spaceId, CompletionHandler { result ->
        if (result.isSuccessful) {
            //show the data
        } else {
            //handle error
        }
    })
    ```

16. Set MembershipObserver to receive Membership events

    ```kotlin
    webex.memberships.setMembershipObserver(object : MembershipObserver {
        override fun onEvent(event: MembershipObserver.MembershipEvent?) {
            when (event) {
                is MembershipObserver.MembershipCreated -> {
                    //The event when a new membership has added to a space.
                    ...
                }
                is MembershipObserver.MembershipUpdated -> {
                    //The event when a membership moderator status changed
                    ...
                }
                is MembershipObserver.MembershipDeleted -> {
                    //The event when a membership has been removed from a space.
                    ...
                }
                is MembershipObserver.MembershipMessageSeen -> {
                    //The event when a user has sent a read receipt
                    ...
                }
            }
        }
    })
    ```

17. Set SpaceObserver to receive Space events

    ```kotlin
    webex.spaces.setSpaceObserver(object : SpaceObserver {
        override fun onEvent(event: SpaceObserver.SpaceEvent) {
            when (event) {
                is SpaceObserver.SpaceCallStarted -> {
                    //The event when a space call was started
                    ...
                }
                is SpaceObserver.SpaceCallEnded -> {
                    //The event when a space call has ended
                    ...
                }
                is SpaceObserver.SpaceCreated -> {
                    //The event when a new space was created
                    ...
                }
                is SpaceObserver.SpaceUpdated -> {
                    //The event when a space was changed (usually a rename)
                    ...
                }
            }
        }
    })
    ```

18. Get space meeting details

    ```kotlin
    webex.spaces().getMeeting(spaceId, new CompletionHandler<SpaceMeeting>() {
        @Override
        public void onComplete(Result<SpaceMeeting> result) {
            if (result.isSuccessful()){
                SpaceMeeting spaceMeeting = result.getData();
                ...
            }
        }
    });
    ```

19. Get read status of a space

    ```kotlin
    webex.spaces().getWithReadStatus(spaceId, new CompletionHandler<SpaceReadStatus>() {
        @Override
        public void onComplete(Result<SpaceReadStatus> result) {
            if (result.isSuccessful()){
                SpaceReadStatus spaceReadStatus = result.getData();
                ...
            }
        }
    });
    ```

20. Join password-protected meetings

    ```kotlin
    mediaOption.setModerator(isModerator: Boolean)
    mediaOption.setPin(pin: String)
    ```

21. Change the composite video layout during a call

    ```kotlin
    activeCall.setCompositedVideoLayout(layout: MediaOption.CompositedVideoLayout)
    ```

22. Specify how the remote video adjusts its content to be rendered in a view

    ```kotlin
    activeCall.setRemoteVideoRenderMode(mode);
    ```
    Use a completion handler to get the result of success or failure.
    ```
    activeCall..setRemoteVideoRenderMode(mode, CompletionHandler {
        it.let {
            if (it.isSuccessful) {
                // callback returned success
            } else {
                // callback returned failure
            }
        }
    })
    ```
23. Change the max sending fps for video

    ```kotlin
    webex.phone.setAdvancedSetting(AdvancedSetting.VideoMaxTxFPS(value: Int) as AdvancedSetting<*>)
    ```
24. Enable(disable) android.hardware.camera2

    ```kotlin
    webex.phone.setAdvancedSetting(AdvancedSetting.VideoEnableCamera2(value: Boolean) as AdvancedSetting<*>)
    ```
25. Whether the app can continue video streaming when the app is in background

    ```kotlin
    webex.phone.enableBackgroundStream(enable: Boolean)
    ```
26. Get a list of spaces that have an ongoing call

    ```kotlin
    webex.spaces.listWithActiveCalls(CompletionHandler { result ->
        if (result.isSuccessful) {
            // callback returned success, result.data gives data if any
        } else {
            // callback returned failure
        }
    })
    ```
27. Check if the message mentioned everyone in space

    ```kotlin
    message.isAllMentioned()
    ```
28. Get all people mentioned in the message

    ```kotlin
    message.getMentions()
    ```
29. Change the max capture fps when screen sharing

    ```kotlin
    webex.phone.setAdvancedSetting(AdvancedSetting.ShareMaxCaptureFPS(value: Int) as AdvancedSetting<*>)
    ```
30. Switch the audio play output mode during a call

    ```kotlin
    activeCall.switchAudioOutput(mode: Call.AudioOutputMode);
    ```

31. Enable/Disable Background Noise Removal(BNR)

    ```kotlin
    webex.phone.enableAudioBNR(enable: Boolean)
    ```
32. Set Background Noise Removal(BNR) mode

    ```kotlin
    webex.phone.setAudioBNRMode(mode: Phone.AudioBRNMode)
    ```
33. Edit a message

    ```kotlin
    webex.messages.edit(originalMessage, messageText, mentions, CompletionHandler { result ->
        if (result.isSuccessful) {
            // message edit success
            val editedMessage = result.data
        } else {
            // message edit failure
        }
    })
    ```
34. Enable/Disable background connection

    ```kotlin
    webex.phone.enableBackgroundConnection(enable: Boolean)
    ```

35. Enable/Disable console logging

    ```kotlin
    webex.enableConsoleLogger(enable: Boolean)
    ```

36. Set log level of logging

    ```kotlin
    webex.setLogLevel(logLevel: LogLevel)
    ```

37. Get the supported product mode capabilities for the current user
    ```kotlin
    var capability = webex.people.getProductCapability()
    var hasCalling = capability.isCallingSupported()
    var hasMessaging = capability.isMessagingSupported()
    var hasMeeting = capability.isMeetingSupported()
    ```

38. Call history

    The SDK provides call history functionality to retrieve, manage, and monitor call records from One-to-One direct calls.

    1. Get call history records
    ```kotlin
    // Returns a collection of CallHistoryRecord objects containing
    val callHistoryItems = webex.phone.getCallHistory()
    ```

    2. Remove call history records
    ```kotlin
    // Removes specific call history records using their unique identifiers
    // Use the record IDs obtained from getCallHistory() or event callbacks
    webex.phone.removeCallHistoryRecords(recordIds: List<String>)
    ```
    3. Register for call history events
    ```kotlin
     webex.phone.setOnCallHistoryEventListener { result ->
         if (result.isSuccessful) {
             val event =  result.data
             when (event) {
                 is CallHistoryEvent.SyncCompleted -> { /* Call history synchronization completed */ }
                 is CallHistoryEvent.Removed -> { /* Call history records removed successfully. use event.data */ }
                 is CallHistoryEvent.RemoveFailed -> { /* Call history record removal failed */ }
             }
         }
     } 
    ```