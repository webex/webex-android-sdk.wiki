# Introduction

In Webex, meetings can be broadly classified into Webex Meetings and Space Meetings. Set of features available in each of these meeting types are different. As a result meeting experience differs.

Goal of improved meetings in a space is to provide a single meeting experience which is a superset of Webex Meeting and Space Meetings. Meeting experience would be same regardless of how the meeting is joined or where it is scheduled from.

# New key behavior changes in space meetings

* Dynamic meeting ID and URL. URL includes /MTID. This makes concurrent meetings by different hosts in the same space possible. 

* Ad-hoc meeting/Instant meeting has new meeting URL everytime. Earlier in instant meeting same static URL were used all the time.

* Only people internal to the organization can be a host. External members can be made host/co-hosts after the meeting starts.

* When a meeting is scheduled, only invited members can join the meeting automatically. Guests even if members in the space must wait in lobby.

* Earlier meeting experience and feature set was tied to meeting sponsor's entitlement. Meeting sponsor is one who created the space. With improved space meetings, concept of meeting sponsorship is removed. Host's license determines meeting capabilities. 
If you have a license and you're in the same organization as the person who created the space, you can schedule or start a meeting in that space. If you're not in the same organization, you won't be able to schedule or start meetings in that space. Eventually participants external to the org will be able to schedule meetings in the space and start instant meeting. This would be available as a feature update in 2023.

* For scheduled meetings, if the user is not part of the space then there is a requirement to enter the password. On entering incorrect password few times, captcha information is provided along with appropriate error code via API. Subsequently correct password and captcha information is required for user to be able to successfully join the meeting.


# Password and Captcha

Password and Captcha flow is applicable only when dialing a meeting sip uri (Eg: 12345678901@webex.com or sip:11111111111@webex.com). Existing webex.phone.dial API is enhanced with new error codes and new APIs in MediaOption to support Captcha. Below is a typical flow and handling expected in application. 


```
webex.phone.dial(input, option, CompletionHandler { result ->
    if (result.isSuccessful) {
        // Success. Do necessary handling
        } else {
            result.error?.let { error ->
                when(error.errorCode){
                    WebexError.ErrorCode.HOST_PIN_OR_MEETING_PASSWORD_REQUIRED.code -> {
                        // Prompt user for password. Use MediaOption param in dial API for providing password
                    }
                    WebexError.ErrorCode.INVALID_PASSWORD.code -> {
                         // Prompt user for password. Use MediaOption param in dial API for providing password
                    }
                    WebexError.ErrorCode.CAPTCHA_REQUIRED.code -> {
                         // Prompt user to enter password, captcha. Use MediaOption param in dial API for providing password, captcha value entered by user and captcha id. Captcha ID, Image URL, Audio URL are part of the error data which is Phone.Captcha sent with this error.
                    }
                    WebexError.ErrorCode.INVALID_PASSWORD_WITH_CAPTCHA.code -> {
                         // Prompt user to enter password, captcha. Use MediaOption param in dial API for providing password, captcha value entered by user and captcha id. Captcha ID, Image URL, Audio URL are part of the error data which is Phone.Captcha sent with this error.
                    }
                    else -> {
                        
                    }

                }
            } ?: run {
                
        }
    }
})
```

A new API is added for refreshing the meeting captcha code if present.

```
webex.phone.refreshMeetingCaptcha(CompletionHandler { result ->
    result?.let {
        //result.data is of type Phone.Captcha
    }
})
```
