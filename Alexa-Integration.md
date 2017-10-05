## Overview of Functionality
IPTV will be transitioning to Alexa as speech recognition technology.  Alexa enables users to input voice commands from the Video Streaming Service remote module to the Set Top Box (STB), replacing the legacy voice command system in use currently.  

## Alexa Companion App
The Alexa Companion App is a free mobile App for iOS, Android and Fire Tablet that will serve as a link between the Amazon Alexa device (such as Echo) and the STB.<br>

<img src="https://8tz2iw-dm2306.files.1drv.com/y4mb7kPf1tVA5a8GfpOf43MFUgN1ud_I-fwCShzuLrEZF8usMCns2TkM_7Ql15S20xJlaH5oNFrNJy0NuZgWM0zEtil-ooOAvUlFxdzcnroo8xU0JnRwc1mOlvAw6HALczSMXUIU1kEJwIluot-h8F5nzBoVt_56hxRT4OXBz45r8XNbK57OZn-wIbT02vLJXhzKU507SI_jeWM9qGVvYau7Q?width=1503&height=519&cropmode=none">

The Orchestrator service is an orchestration layer that enables client apps (set-top box, mobile devices and the FiOS website) to interact the back end services.   Apps make calls into Maestro to perform various actions such as setup calls - bootup, auth, user preferences, account and device management. Maestro orchestrates all search and playback related APIs and provides client apps with the metadata about the content.

## Video Skills Proxy
Using Amazon Alexa terminology, a "skill" is a unique capability configured through an API we will build called the Video Skill API.  The Video Skill API communicates with Video Service.

The Video Skill ecosystem consists of the following.
*  **Customers** interacting with the Alexa device and the video services.
* The **Video Skill API** is a schema containing the [voice commands](https://github.com/larz7/larzworksamples/wiki/Alexa-Integration#voice-commands) and converts them to directives (JSON messages) that are sent to the Voice Skill Service.
*  **AWS Lambda** is a cloud compute service offered by AWS that hosts the Video Skill Service code.
* The **Voice Skill Service** receives messages from the Video Skill API and sends them to Video Services using the accessToken provided during authentication flow.

### Voice Commands
There are three distinct use case scenarios for the Alexa voice command system.

1. Functionality during real-time programming
2. Trick functionality for Video On Demand (VOD)
3. Searching across content (aka "assets")

The search system is configured to function using the following voice commands.

| Command   |     Usage     | 
|----------|-------------|
| “_Tune to channel x_” | real-time| 
| “_pause_” |real-time, VOD | 
| “_play_” | real-time, VOD| 
| “_rewind x second or minutes_"  | VOD | 
|“_fast forward x second or minutes_"  | VOD| 
| “_mute audio_”  |real-time, VOD | 
|“_lower volume_”  | real-time, VOD| 
|“_increase volume_” |real-time, VOD | 
|"_search for..._" |content search | 

Note: content searches use asset metadata to retrieve results.  For example, title, actors, plot synopsis, recommendations, etc.

If functionality is not available for a given scenario (such as attempting to use fast forward during a live broadcast) the system response will be "_Functionality not available for this type of programming._" 

For each Alexa Linked account, Alexa cloud sends a Discover directive in a periodic interval to the Verizon Skill Proxy.

In addition to the periodic message, Alexa also sends the same Discover directive when a user has initiated device pairing by selecting "Manage Devices" in the Alexa Companion App.

Account-Services has an API /v1/account/devices which returns information of all the devices under a given account.

The Discover directive sent from Alexa Cloud has the following fields.

Alexa Cloud expects a response which contains an array of Endpoint objects for every Alexa capable device under the User's account.

## Integration
The snapshot below shows the configuration page for the custom skills added by a third party developer.
<img src="https://9tz2iw-dm2306.files.1drv.com/y4mSb8Ka_WNRDQ8eX2K-tfnqh-yZdPXNpTTyTytblkuGO-mbJtijyuWtiWGMxyHdWaT6HAWOBVpzIDL59WJMOo2u3ZOwCoVJTmvUWWv1bdu51aY9XIr2wyaf40OS5xVHTQ9QCifXQV3hMkjJFqhWpGMCr4WjJ9OsEut2sE3NNtlRak-6uY1AWibX7IuL8QhB_xo9Md--97MhAXx8OgTb_MiPA?width=806&height=1079&cropmode=none">

| Field   |     Description     | 
|----------|-------------|
|  Service Endpoint Type | TBD| 
|Authorization URL |Used by the Alexa Companion App to request the authorization code from the AuthServer. | 
| Client Id |TBD| 
| Domain List  | TBD | 
|Scope | TBD| 
| Redirect URLs  |Used by the AuthServer to redirect the user after a successful SSO login along with the authorization code. | 
|Authorization Grant Type | TBD| 
|Access Token URI|The authorization code is used by Alexa Cloud to retrieve the access token and refresh token.  | 
|Client Secret |TBD | 
|Client Authorization Scheme |TBD | 

### Auth Server
The AuthServer is used to provide authentication service (accessToken) for Alexa companion app/ Alexa Video Skill Service to communicate with the VZ services with the which in turn can communicate with the STB. It also provides the DB service for keeping track of the pairing between an Alexa device and an STB for each account.

## Cloud Details
### Eventing
Alexa Cloud expects certain device state related information to be made aware of in the form of "Events" for the following reasons:

* Events help verify the customer is using Video Services, which allows us to bias ambiguous customer requests towards video (and away from music). For example, ‘play Star Wars’ could be the soundtrack or the movie. With events, it will resolve to the movie.
* Events inform the Alexa platform to route transport commands through to Video services, rather than taking action on the Alexa device itself. While your video service/device is active, ‘Alexa pause’ will send the request to you instead of the Echo device.
* Events inform Video which of potentially multiple services should get the request by knowing which is actively in use. This is critical for a predictable experience for customers, where their video requests are routed to the service they are currently using (they can always ask explicitly for another skill)
* In the future, events will allow customers to select on screen items with voice. For example, “_show me popular comedies_” could display a list of results which are sent to Alexa via a LIST_ACTIVE event. A customer voice selection would then choose from on screen items instead of the broad catalog.

### SNS Event Messages
Amazon Simple Notification Service (Amazon SNS) is a web service that enables applications, end-users, and devices to instantly send and receive notifications from the cloud.  Amazon Simple Notification Service (SNS) is a flexible, fully managed pub/sub messaging and mobile notifications service for coordinating the delivery of messages to subscribing endpoints and clients. With SNS you can fan-out messages to a large number of subscribers, including distributed systems and services, and mobile devices.

Alexa expects events to be sent via the AWS SNS framework. We are expected to create a SNS topic and publish events from all Alexa capable STBs to this topic.

| Command   |     Description     |  Timing |
|----------|-------------|------|
| POWER_ON |  This event describes the device waking from an off or low power state, or an application launching. This event signals a customer's intent to use the device or service. | One time at event occurrence |
| IN_USE |   This event describes discrete customer activity that can be considered active use. Remote control usage, a Channel Navigation, an Application Launched, Video Playback started, Transport Controls used, etc. These events should NOT be passive, like ‘video is playing’.   |   Once when state changes and once every 5 minutes if continued. |
| IS_PLAYING (playing, paused) |This event describes that video playback is currently underway. This event at a minimum should include the IS_PLAYING flag, and optionally the state of the player (playing, paused). |    Once when state changes and every 30 minutes while player is active. |
| POWER_OFF |    This event describes the device powering off/entering low power mode or application exit. This event signals a customer's intent to stop using the device or service. This is critical to releasing platform focus on Video devices and return to standard 'music' mode.   |  One time at event occurrence |

### SNS Event API
Following is the format expected of the SNS message.

The endpointId below is base64 encoded version of  `{"skillId":"amzn1.ask.skill.6846bb3a-108c-4947-a3c2-02c3ff605e36","stage":"development"}` followed by the actual endpointId of the device assigned during Discovery. 

> Example: eyJza2lsbElkdummysyntaxnNraWxsLjY4NDZiYjNhdummysyntaxNWUzNiIsInN0YWdlIjoiZGV2ZWxvcG1lbnQifQ==_endpointId` 

<img src="https://9nz2iw-dm2306.files.1drv.com/y4mVFgLjW-r55rlx4Zu1mD-5_o3sn7yCLE_ibUz0fj7LIECpgub9eBJk5zww2oO03r4KUIKfVF3T5WfKqhjxB6ku1usewe7Zs_GySWERe0AfMrqy0AwYEOcDKJ0VR2VDISwn7_NKhLd1Mm9J3lmy3mk5rHAeD5VEpSKeFYROvULZXXnUy0LLXJLVSlghKnU7sXXjxHKZmWoCt1Kk6hHxo31gw?width=483&height=249&cropmode=none">