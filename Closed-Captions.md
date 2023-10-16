## Closed Captions

Closed Captions offer a text alternative to spoken dialogue, enabling participants in a meeting to read spoken content. This becomes particularly useful in ensuring accessibility and understanding of the content being discussed during a  meeting. During the  meeting, closed captions can be enabled or disabled. This functionality is available starting from SDK version 3.10.0.

## API Usage Examples for Closed Captions

### 1. To check if Closed captions are allowed
Before you start using Closed Captions during a meeting, check to make sure they are allowed in the ongoing meeting to avoid any issues.
```kotlin
var isAllowed = call.isClosedCaptionAllowed
```

### 2. To check if Closed captions are enabled
Check if Closed Captions are enabled for the current meeting.
```kotlin
var isEnabled = call.isClosedCaptionEnabled
```

### 3. Toggling Closed Captions
Use a toggle to turn Closed Captions on or off during a meeting. It's an asynchronous process, the CompletionHandler will indicate if the operation was successful or not
>**Note**
> It is recommended to rely on ```onClosedCaptionsInfoChanged``` callback, when captions are enabled to get the latest info changes.
```kotlin
call?.toggleClosedCaption(enable) {
    if (it.isSuccessful) {
        // captions toggled successfully
    } else {
        // toggle failed
    }
}
```

### 4. Implement a Call observer callback for Info change
To get the latest Closed Captions info for current spoken language and translation language, implement a ```CallObserverInterface.onClosedCaptionsInfoChanged()``` callback. Make sure for this meeting the captions are allowed and enabled.
```kotlin
call?.setObserver(object : CallObserver {
    override fun onClosedCaptionsInfoChanged(closedCaptionsInfo: ClosedCaptionsInfo) {
        // Use this callback to update UI for Spoken or Translation language
    }
})
```

### 5. Retrieve Closed Caption info object.
Use this API to get the Closed Captions info object, which will have information such as the current spoken and translation languages. Captions need to be enabled for using this API.
```kotlin
val ccInfo = call?.getClosedCaptionsInfo()
```



### 6. Setting spoken language
In instances that demand a change in the spoken language, ```setCurrentSpokenLanguage()``` API can be used. However, it's crucial to note that spoken language can only be changed by the host, to ensure controlled communication flow.
```kotlin
callObj.setSpokenLanguage(languageItem.code ) {
    if (it.isSuccessful) {
        // spoken language changed successfully
    }
}
```

### 7. Setting translation language
This API is used to change the language of closed captions. This is the language in which the text is notified to the application
```kotlin
callObj.setTranslationLanguage(languageItem.code ) {
    if (it.isSuccessful) {
        // translation language changed successfully
    }
}
```

### 8. Accessing All Received Closed Captions
Get a full list of all Closed Captions from the start of the meeting to now, letting users see previous captions.
```kotlin
val captionItems = call?.getClosedCaptions()
```

### 9. Managing Incoming Closed Captions
Implement a ```CallObserverInterface.onClosedCaptionsArrived()``` callback to manage and show new Closed Captions as they arrive during a meeting.
```kotlin
call?.setObserver(object : CallObserver {
    override fun onClosedCaptionsArrived(captions: CaptionItem) {
        // Show your captions here
    }
})
```
```CaptionItem``` object holds caption text, speaker ID, display name, and an ```isFinal``` flag. ```onCaptionArrived()``` is triggered initially with each spoken word ('isFinal=false'), and upon the speaker’s pause or stop, it refines the text for accuracy and context, triggering again with 'isFinal=true'.
And 'isFinal=true' indicates that the sentence is complete.

> **For example : Speaker: "Hello developer how are you"  will trigger following callbacks** <br>
> 
>1st callback : hello  -> isFinal=false <br>
>2nd callback : hello developer -> isFinal=false <br>
>3rd callback : hello developer how are -> isFinal=false <br>
>4th callback : hello developer how are you and -> isFinal=false  (here "and" was false detection) <br>
> 
> **Speaker took a pause or stopped talking** <br>
> 
>5th callback : hello developer, how are you ? -> isFinal=true (Normalised statement in terms of context and grammar)


## Conclusion
With these API examples, developers can craft an inclusive and enriched user experience, ensuring that communication during meetings is accessible and comprehendible to all participants. Utilizing these API functionalities fosters a supportive and collaborative environment, notably in multilingual and diverse settings.