Here is a regression testing plan of [Larix Broadcaster](https://softvelum.com/larix/android/) application for Android.


* Larix is set to stream 720p@30fps encoded to H.264 unless otherwise is specified.
* Plus (+) symbol means this test is performed via this protocol. If the cell is empty, the test is not run.
* Target app is the receiving software which this test is run with.
* Each test is run for 5 minutes unless otherwise is specified: we test if the connection is established and the content is delivered.
* No authentication is set by default, unless otherwise is specified in tests.

***


|Feature|Target app|RTMP|SRT|RTSP|Comments|
|---|---|:---:|:---:|:---:|---|
|Basic Nimble|Nimble|+|+|+||
|Nimble SSL|Nimble|+|||RTMP over SSL|
|Basic Wowza|Wowza|+|+|+||
|Wowza SSL|Wowza|+|||RTMP over SSL|
|Wowza Cloud|Wowza Cloud|+|+|+||
|Basic vMix|vMix||+|||
|SRT transmit|srt-live-transmit||+|||
|YouTube|YouTube Live|+||||
|Facebook|Facebook Live|+|||Facebook works only via RTMPS|
|Twitch|Twitch|+||||
|Periscope|Periscope|+|||Target type="Periscope"|
|URL Auth|Nimble|+|||Target type="Default", URL-based authentication with "rtmpauth="|
|RTMP Auth|Nimble|+|||Target type="RTMP authentication" user+password|
|RTMP Auth|Wowza|+|||Target type="RTMP authentication"|
|RTMP Auth|Wowza Cloud|+|||Target type="RTMP authentication"|
|Limelight Auth|Limelight|+|||Target type="Limelight"|
|Akamai Auth|Akamai|+|||Target type="Akamai"|
|RTSP Auth|Nimble|||+|Standard RTSP authentication user+password|
|SRT passphrase|Nimble||+||Test SRT encryption|
|SRT passphrase|srt-live-transmit||+||Test SRT encryption|
|SRT streamid|Nimble||+||Test SRT streamid parameter|
|SRT streamid|SRTMini||+||Test SRT streamid parameter|
|Pause|Nimble|+|+|+|During broadcast, long tap on Start sets the stream on pause. Check that video and audio and in sync.|
|Video-only|Nimble|+|+|+|Set all connections into video-only mode|
|Audio-only|Nimble|+|+|+|Set all connections into audio-only mode|
|Full audio only|Nimble|+|+|+|Settings / Audio / Audio-only capture disables video preview and sends audio-only streams|
|H.265|Nimble|+|+|+|Check if HEVC is delivered and played|
|H.265|srt-live-transmit||+||Check if HEVC is delivered and played|
|IPv6|Nimble||+||make sure IPv6 delivery works|
|Endurance test|Nimble|+|+|+|Make it sweat! Run 3 simultaneous connections for at least 1 hour without stopping, set pauses, switch cameras|


***


Some side notes:
* Nimble = Nimble Streamer
* Wowza = Wowza Streaming Engine
* Wowza Cloud = Wowza Streaming Cloud
* Akamai CDN and Limelight CDN authentication targets are tested via Dacast web service.
* SRTMini = SRTMiniServer by Garanin Apps
* srt-live-transmit is an official reference tool for SRT library
