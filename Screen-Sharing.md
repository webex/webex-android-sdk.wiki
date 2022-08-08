Webex SDK provide a function to share the whole screen of your Android mobile device in a call, including both p2p call and group call. 

### Start Screen Sharing
```java
activeCall.startSharing(r -> Ln.d("startSharing result: " + r));
```
NOTE:
1. If the call is not in CONNECTED status or you have already shared screen in this call, the callback of startSharing() method will receive an error.
2. At the first time of request to share screen, Android system will popup the following alert dialog to warn user the whole screen will be captured. Once the "Don't show again" box is checked, it will no longer be shown again. 
![share-content-warning](https://github.com/webex/webex-android-sdk-example/blob/62d85196e8c1216d1841f9890318c8b8ea1554af/docs/image2018-3-21_17-23-57.png)

### Stop Screen Sharing
```java
activeCall.stopSharing(r -> Ln.d("stopSharing result: " + r));
```
After successfully start/stop screen sharing, the SendingSharingEvent will be sent out through CallObserver.onMediaChanged() callback, whose isSending() method will return corresponding true/false.

### Status of Screen Sharing (ON/OFF)
```java
boolean isSharing = activeCall.isSendingSharing();
```