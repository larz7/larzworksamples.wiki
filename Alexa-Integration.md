## Overview
IPTV will be transitioning to Alexa as speech recognition technology.  Alexa enables users to input voice commands from remote module to the Set Top Box (STB), replacing the legacy voice command system in use currently.  

There are three distinct use case scenarios for the Alexa voice command system.

1. Functionality during real-time programming
2. "Trick" functionality for Video On Demand (VOD)
3. Searching across content (aka "assets")

Content searches use asset metadata to retrieve results.  For example, title, actors, plot synopsis, recommendations, etc.

## Voice Commands
For a proof of concept, the search system is configured to function using the following voice commands.

“_Tune to channel x_” (real-time)<br>
“_pause_”
“_play_”
“_rewind x second or minutes_" (VOD)
“_fast forward x second or minutes_" (VOD)
“_mute audio_” (real-time, VOD)
“_lower volume_” (real-time, VOD)
“_increase volume_” (real-time, VOD)
"_search for..._" (content search)

If functionality is not available for a given scenario (such as attempting to use fast forward during a live broadcast) the system response will be "functionality not available for this type of programming." 