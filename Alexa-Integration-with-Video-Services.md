## Overview of Functionality
IPTV will be transitioning to Alexa for integrating speech recognition technology recognized by remote modules used by Video Services to communicate with Set Top Boxes (STBs).

## About Video Services
The Video Services ecosystem consists of the following.
* The **Video Skills API** is a schema containing [voice commands](https://github.com/larz7/larzworksamples/wiki/Alexa-Integration#voice-commands) which are converted to Directives (JSON messages) that are sent to Video Services.
* **Video Services is composed of several microservices**.  Some microservices receive messages from the Video Skills API which sends them back to those microservices using the accessToken provided during authentication flow.
*  **AWS Lambda** is a cloud service offered by AWS that will host Video Services code (microservices) supporting the Video Skills API.
*  **Customers** interacting with the Alexa device and Video Services.

## Video Skills API
In Amazon Alexa terminology, a skill is a unique capability configured through a customized API that needs to be built.  The Video Skills API will serve to communicate with Video Services supporting streaming video content.

### Voice Commands
There are three distinct customer use case scenarios for the Alexa voice command system within Video Services.

1. Functionality during real-time programming.
2. Trick functionality for Video On Demand (VOD) and Digital Video Recording (DVR) playback.
3. Searching across content (aka "assets"), including customer favorites and recommendations.

The search system will initially be configured to function using the following voice commands.

| Command   |     Usage     | 
|----------|-------------|
| “_Tune to channel x_” | real-time| 
| “_pause_” |real-time, VOD, DVR | 
| “_play_” | real-time, VOD, DVR| 
| “_rewind x second or minutes_"  | VOD, DVR | 
|“_fast forward x second or minutes_"  | VOD, DVR| 
| “_mute audio_”  |real-time, VOD, DVR | 
|“_lower volume_”  | real-time, VOD, DVR| 
|“_increase volume_” |real-time, VOD, DVR | 
|"_search for..._" |content search, VOD, DVR | 

Note: video searches use asset metadata to retrieve results. For example, title, actors, plot synopsis, etc.

If functionality is not available for a given scenario (such as attempting to use fast forward during live programming) the Alexa response will be "_Functionality is not available for this type of programming._."

## Alexa Companion App
The Alexa Companion App is a prerequisite for building a link between customers' Amazon Alexa devices (such as Echo) and STBs. The Alexa Companion App is free for iOS, Android and Fire Operating Systems.

From [alexa.amazon.com](https://alexa.amazon.com), use the setup wizard to configure new Alexa devices to an STB for development testing.

<img src="https://8tz2iw-dm2306.files.1drv.com/y4mb7kPf1tVA5a8GfpOf43MFUgN1ud_I-fwCShzuLrEZF8usMCns2TkM_7Ql15S20xJlaH5oNFrNJy0NuZgWM0zEtil-ooOAvUlFxdzcnroo8xU0JnRwc1mOlvAw6HALczSMXUIU1kEJwIluot-h8F5nzBoVt_56hxRT4OXBz45r8XNbK57OZn-wIbT02vLJXhzKU507SI_jeWM9qGVvYau7Q?width=1503&height=519&cropmode=none"> 

## Alexa Integration
The screen shot below shows the configuration page for account linking.  This will create links between Alexa and Video Services users.
<img src="https://8dz2iw-dm2306.files.1drv.com/y4mRkmWelFQGOpX544Fp8Ptro6X7itJ8CEON4hDNxT1p6NAdzHNAO2rjipvS9JW7UCfb1hEc3KnfbGzB0ZGVlYaj5GKWfFlMl_xuQV8fdrLfHw0abn2JZ8VAAJbQL10oB-S8bJznA0srsuOn8-zcoXSODwDHOFGXE0B9nVv_oIc58bE4JtqB9cwmgfJXdmxGKABKbfqBTKUPp0xMROeryWpQg?width=806&height=1079&cropmode=none">

| Field   |     Description     | 
|----------|-------------|
| Service Endpoint Type | TBD| 
| Authorization URL |Used by the Alexa Companion App to request the authorization code from the AuthServer. | 
| Client Id |A custom value to designate linking to a skill in the API.| 
| Domain List  | Enter any domains other than the Authorization URL where content is retrieved. | 
|Scope | TBD | 
| Redirect URLs  |Used by the OAuthServer to redirect the user and linked authorization code after a successful SSO.| 
|Authorization Grant Type | Select Implicit grant.| 
|Access Token URI|The authorization code is used by Alexa Cloud to retrieve the access token and refresh token.  | 
|Client Secret |A string statement to allow Alexa to authenticate with the Access Token URI.| 
|Client Authorization Scheme |Select HTTP basic. | 

### Data Flow

* For each Alexa Linked account, Alexa Cloud sends a Discover directive in a periodic interval to the Video Skills API.  This is a JSON message to discover is asking what skills are being used.  The Discover directive has the following fields.
<img src="https://6tz2iw-dm2306.files.1drv.com/y4mSRAJGntLj36Qqvbw6cowSlGm9toMOF3vJCJPuV56_Zpa-bTJVy3GnPESqLD1IjgnuzxtFm43ipTiPKKl3gm_sCOrlPfowLOdGRs2CLyNoubWClilfzyb3JE2eEctEJK-FAW-T9IEXKGo_rMOiqtSR7SdAvylMQuUC35EZN7gEP_GQtcBotfk2KYMvanx_sHIhtz2g6IpXqQX6_dASk0ISw?width=1250&height=504&cropmode=none">

* In addition to the periodic message, Alexa also sends the same Discover directive when a user has initiated device pairing by selecting Manage Devices in the Alexa Companion App.

* The Account-Services microservice uses an API ``/v1/account/devices`` which returns details of all the devices under a given account.

* Alexa Cloud expects a response which contains an array of Endpoint objects for each Alexa device within a User account.
<img src="https://9dz2iw-dm2306.files.1drv.com/y4m2UNWxH3xiu_KE7FBIEzTHfKsFh_v7Ny3wulFguA1p3qmPK9-dm1jLu3-W5_u8gdHKS8EQUGR5x4pojZ_f5oMpHD_aFP8CEPMCDjNnWOR-HGBcdbqWNp8Funbr2CSgUV4Pip8v-0nIBoapj8cxJRcrhrXbLPjUYjM0dq-PStEI4ajQ9JzpF1AA0N01aGnk_ssx-t8c41ck9gyXxhx6h594Q?width=1258&height=1178&cropmode=none">

### OAuth Server
The OAuthServer is used to provide authentication service (accessToken) for the Alexa Companion App and Alexa Skill API to communicate with the Video Services which in turn communicates with STBs. It also provides the service for keeping track of the pairing between an Alexa device and a STB for each account.

## Cloud Details
### Eventing
Alexa Cloud expects device state related information to be made aware of in the form of Events for the following reasons.

* Events verify the customer is using Video Services, which allows for non-ambiguous customer requests towards video (and away from music). For example, ‘play Star Wars’ could refer to the soundtrack or the movie. With Events, the request will resolve to the movie.
* Events inform the Alexa platform to route transport commands through to Video Services rather than taking action on the Alexa device itself. For example, the ‘_Alexa pause_’ command will send the request to Video Services instead of the Echo device.
* Events inform Video Services which of its microservices should get the request by knowing which is actively in use. This is critical for a predictable customer experience.
* In the future, events will allow customers to select on screen items with voice. For example, “_show me popular comedies_” could display a list of results which are sent to Alexa via a LIST_ACTIVE event. A customer voice selection would then choose from on screen items instead of the broad catalog from metadata.

### SNS Event Messages
Amazon Simple Notification Service (Amazon SNS) is a web service that uses pub/sub messaging and mobile notifications services for coordinating the delivery of messages to subscribing endpoints and clients.

Alexa expects Events to be sent via the AWS SNS framework. Video Services is required to have a SNS topic and publish Events from all Alexa capable STBs to the designated topic.

| Command   |     Description     |  Timing |
|----------|-------------|------|
| POWER_ON |  Identifies the device waking from an off or low power state, or an application launching. This event signals a customer's intent to use the device or service. | One time at event occurrence. |
| IN_USE |  Identifies customer activity that can be considered active use. For example, remote control usage, channel navigation, an application launched, video playback started, etc. These events should not be passive.  For example, ‘_video is playing_’.   |  State changes every 5 minutes if continued. |
| IS_PLAYING (playing, paused) |Describes video playback as occurring. This event should include the IS_PLAYING flag, and optionally the state of the player (playing, paused). |    Once when state changes and every 30 minutes while player is active. |
| POWER_OFF | Identifies the device powering off/entering low power mode or application exit. This event signals a customer's intent to stop using the device or service. This is critical to releasing platform focus on video devices and return to standard 'music' mode.   |  One time at event occurrence. |

### SNS Event API
The SNS message needs to be in the following format.
<img src="<img src="https://99z2iw-dm2306.files.1drv.com/y4m_Tp9ykOT1ij7Fxo_qd5WwzMcH0qhT5U2UeMlSBT7EOZIqN57Zhjj1JvfL8wdOOw42XQhZR7cIolKO8O-vdVUcqdOmKEb9EnIcepFj6NrjQnZiYrFVomOuTJslOcx3IoDqDfWlPvGfKy-NDfNYuVWbV-ROZQs6zR0XsV5covQ_0-hrIR6yXzfmpj1VKNWomBcicqjNNbZ8rk6kJwQmMKISQ?width=469&height=168&cropmode=none" width="469" height="168" />">

The endpointId is a base64 encoded version of  `{"skillId":"amzn1.ask.skill.6846bb3a-108c-4947-a3c2-02c3ff605e36","stage":"development"}` followed by the actual endpointId of the device assigned during Discovery. 

> Example: eyJza2lsbElkdummystringNraWxsLjY4NDZiYjNhdummystringNWUzNiIsInN0dummystring2ZWxvcdummystring==_endpointId` 


