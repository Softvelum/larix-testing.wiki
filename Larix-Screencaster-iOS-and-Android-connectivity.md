Here is a regression testing plan of [Larix Screencaster](https://softvelum.com/larix/) application. This test plan is applicable for Screencaster on both iOS and Android.
This is similar to testing the Broadcaster but some tests are not there. Some features are not applicable here, some product targets are skipped for the sake of simplicity.

* Larix is set to stream in H.264 unless otherwise is specified.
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
|9|YouTube|YouTube Live|+|||||
|10|Facebook|Facebook Live|+||||Facebook works only via RTMPS|
|11|Twitch|Twitch|+|||||
|12|Periscope|Periscope|+||||Target type="Periscope"|
|13|URL Auth|Nimble|+||||Target type="Default", URL-based authentication with "rtmpauth="|
|14|RTMP Auth|Nimble|+||||Target type="RTMP authentication" user+password|
|15|RTMP Auth|Wowza|+||||Target type="RTMP authentication"|
|16|RTMP Auth|Wowza Cloud|+||||Target type="RTMP authentication"|
|17|Limelight Auth|Limelight|+||||Target type="Limelight"|
|18|Akamai Auth|Akamai|+||||Target type="Akamai"|
|19|RTSP Auth|Nimble|||+||Standard RTSP authentication user+password|
|20|SRT passphrase|Nimble||+|||Test SRT encryption|
|21|Nimble streamid|Nimble||+|||Test SRT streamid parameter|
|22|H.265|Nimble|+|+|+||Check if HEVC is delivered and played|
|23|Endurance test|Nimble|+|+||+|Make it sweat! Run 3 simultaneous connections for at least 1 hour without stopping, periodically set pauses, switch cameras etc.|

***

Some side notes:
* Nimble = Nimble Streamer
* Wowza = Wowza Streaming Engine
* Wowza Cloud = Wowza Streaming Cloud
* Akamai CDN and Limelight CDN authentication targets are tested via Dacast web service.
* OBS = Open Broadcaster Software OBS Studio
* ristreceiver is an official reference tool for libRIST library
