- TODO Trumpybear  - all this belongs in Documents/Developer/README and todo. Or in TrumpyBear-V2 ?
  collapsed:: true
	- TODO mqttaudio glados test
	  collapsed:: true
		- Gemini, add a test program that is a simple chatbot with glados using the existing classes. We don't want to go through login We just want to chat with our voice and hear glados. we''ll need some way to cancel the loop and start the loog again and a way to quit (^C is good enough)
		- Then we can add some command line options to the test program to handle the ollama stream processing
		- Later we can convert from curl to something that doesn't shell to the OS (REST calls) or add a front end to glados so it has a more standard API
		- Then try asynchio?
	- TODO how should do we do KODI interactions now days. ( zmqtracker -> Something + TV). Better test methods. Is there a place for webrtc?
	- TODO support multiple rangers (one per bear)
	- TODO support more than one zmqtracker (per network probably works now, fallback however is the challenge)
	- TODO Webrtc audio devices + frigate work
	- TODO update mqttaudio to handle:
		-
		  ```Usage:
		    ollama run MODEL [PROMPT] [flags]
		  
		  Flags:
		        --format string           Response format (e.g. json)
		    -h, --help                    help for run
		        --hidethinking            Hide thinking output (if provided)
		        --insecure                Use an insecure registry
		        --keepalive string        Duration to keep a model loaded (e.g. 5m)
		        --nowordwrap              Don't wrap words to the next line automatically
		        --think string[="true"]   Enable thinking mode: true/false or high/medium/low for supported models
		        --verbose                 Show timings for response
		  
		  Environment Variables:
		        OLLAMA_HOST                IP Address for the ollama server (default 127.0.0.1:11434)
		        OLLAMA_NOHISTORY           Do not preserve readline history
		  ```
		- TODO in mqttaudio, set --hidethinking, --nowordwrap python settings,
		- TODO How to handle the 'formatted' returned strings line **stuff**
		- TODO allow GlaDOS or GP Whisper
		- TODO Asyncio Python ?
		- TODO allow Multiple bridges **in the network**. Maybe lots of nodes could use on?