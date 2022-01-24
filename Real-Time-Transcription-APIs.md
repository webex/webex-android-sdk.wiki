# Real Time Transcription
Real-time transcription(RTT) can be received after enabling Webex Assistant(WXA) by the host of the meeting. The WXA can be enabled or disabled before or during a Webex meeting. By using RTT APIs users can enable or disable the WXA and can see the transcriptions during a meeting.

## NOTE: This feature is only available after sdk-version 3.3.0-SNAPSHOT

# Real time transcription API Examples
1. To check if Webex Assistant is enabled

    ```kotlin
    val isEnabled: Boolean = call.getWXA().isEnabled()
    ```        

2. To check if user can control Webex Assistant 
   
    ```kotlin
    val canControl = call.getWXA().canControlWXA()
    ```

    This API helps to check if user has the ability to enable or disable the Webex assistant. 

<ul>
<img src="https://github.com/webex/webex-android-sdk-example/blob/SNAPSHOT/3.3.0/images/can-control-wxa.gif">
</ul>


3. Enabling or disabling Webex Assistant
   
    ```kotlin
    call.getWXA().enableWXA(true /*true to enable otherwise false*/, CompletionHandler { result ->
        Log.d(TAG, "enableWXA callback: result ${result.isSuccessful} isEnabled ${result.data}")
     })
    ```
    
<ul>
<img src="https://github.com/webex/webex-android-sdk-example/blob/SNAPSHOT/3.3.0/images/enable-wxa.gif">
</ul>

4. Registering a transcription arrived listener 
   
    ```kotlin
    call.getWXA()?.setOnTranscriptionArrivedListener( object :
        WXA.OnTranscriptionArrivedListener {
            override fun onTranscriptionArrived(transcription: Transcription) {
                Log.d(TAG, 
                "transcription: ${transcription.content} by ${transcription.personName}")
            }
    })
    ```
<ul>
<img src="https://github.com/webex/webex-android-sdk-example/blob/SNAPSHOT/3.3.0/images/transcriptions-list.gif">
</ul>
