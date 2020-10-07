Here is a regression testing plan of [Larix Broadcaster](https://softvelum.com/larix/ios/) application for iOS.


* Larix is set to stream 720p@30fps encoded to H.264 unless otherwise is specified.
* Plus (+) symbol means this test is performed via this protocol. If the cell is empty, the test is not run.
* Target app is the receiving software which this test is run with.
* Each test is run for 5 minutes unless otherwise is specified: we test if the connection is established and the content is delivered.
* No authentication is set by default, unless otherwise is specified in tests.

***

### Full regression test

|#|Feature|Target app|RTMP|SRT|RTSP|RIST|Comments|
|---|---|---|:---:|:---:|:---:|:---:|---|
|1|Basic Nimble|Nimble|+|+|+|+||
|2|Nimble SSL|Nimble|+||||RTMP over SSL|
|3|Basic Wowza|Wowza|+|+|+|||
|4|Wowza SSL|Wowza|+||||RTMP over SSL|
|5|Wowza Cloud|Wowza Cloud|+|+|+|||
|6|Basic vMix|vMix||+||||
|7|SRT transmit|srt-live-transmit||+||||
|8|SRT OBS|OBS||+||||
|9|RIST|ristreceiver||||+||
|10|YouTube|YouTube Live|+|||||
|11|Facebook|Facebook Live|+||||Facebook works only via RTMPS|
|12|Twitch|Twitch|+|||||
|13|Periscope|Periscope|+||||Target type="Periscope"|
|14|URL Auth|Nimble|+||||Target type="Default", URL-based authentication with "rtmpauth="|
|15|RTMP Auth|Nimble|+||||Target type="RTMP authentication" user+password|
|16|RTMP Auth|Wowza|+||||Target type="RTMP authentication"|
|17|RTMP Auth|Wowza Cloud|+||||Target type="RTMP authentication"|
|18|Limelight Auth|Limelight|+||||Target type="Limelight"|
|19|Akamai Auth|Akamai|+||||Target type="Akamai"|
|20|RTSP Auth|Nimble|||+||Standard RTSP authentication user+password|
|21|SRT passphrase|Nimble||+|||Test SRT encryption|
|22|SRT passphrase|srt-live-transmit||+|||Test SRT encryption|
|23|Nimble streamid|Nimble||+|||Test SRT streamid parameter|
|24|SRTMini streamid|SRTMini||+|||Test SRT streamid parameter|
|25|Stransmit streamid|srt-live-transmit||+|||Test SRT streamid parameter|
|26|Pause|Nimble|+|+|+||During broadcast, long tap on Start sets the stream on pause. Check that video and audio are in sync after these pauses.|
|27|Video-only|Nimble|+|+|+||Set all connections into video-only mode|
|28|Audio-only|Nimble|+|+|+||Set all connections into audio-only mode|
|29|H.265|Nimble|+|+|+||Check if HEVC is delivered and played|
|30|H.265|srt-live-transmit||+|||Check if HEVC is delivered and played|
|31|IPv6|Nimble||+|||make sure IPv6 delivery works|
|32|Endurance test|Nimble|+|+||+|Make it sweat! Run 3 simultaneous connections for at least 1 hour without stopping, periodically set pauses, switch cameras etc.|

***


Some side notes:
* Nimble = Nimble Streamer
* Wowza = Wowza Streaming Engine
* Wowza Cloud = Wowza Streaming Cloud
* Akamai CDN and Limelight CDN authentication targets are tested via Dacast web service.
* OBS = Open Broadcaster Software OBS Studio
* SRTMini = SRTMiniServer by Garanin Apps
* srt-live-transmit is an official reference tool for SRT library
* ristreceiver is an official reference tool for libRIST library
