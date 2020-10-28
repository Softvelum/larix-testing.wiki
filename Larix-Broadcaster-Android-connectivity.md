Here is a regression testing plan of [Larix Broadcaster](https://softvelum.com/larix/android/) application for Android.

### Release life cycle

This is the usual cycle of Larix Broadcaster releases for Android.

1. Developers make initial testing.
1. New release is uploaded to Internal testing track in Google Play Console.
1. Test team runs regression tests set which is defined based on the introduced changes.
1. If some updates are needed, they are released into Internal testing track.
1. After internal testing, the build is promoted into Production track.
1. In some cases after internal testing the build can be promoted into Opened testing track to Beta program users.

Some notes on tests table:
* Larix is set to stream 720p@30fps encoded to H.264 unless otherwise is specified.
* Target application is the receiving software which this test is run with.
* We use [Larix Grove](https://softvelum.com/larix/grove/) for easier setup of connections' details on testers' devices.
* Each test is run for 5 minutes unless otherwise is specified: we test if the connection is established and the content is delivered.
* No authentication is set by default, unless otherwise is specified in tests.
* Plus (+) symbol means this test is applicable and is performed via this protocol. If the cell is empty, the test is not run.
* Each applicable test is set up on tester's device using test case scenario. The results are checked on receiver side using its playback.
* Detailed test cases' scenarios are not listed here at the moment.

### Full regression test

|#|Feature&nbsp;Test&nbsp;Name|Target&nbsp;Application|RTMP|SRT|RTSP|RIST|Comments|
|---|---|---|:---:|:---:|:---:|:---:|---|
|1|Basic streaming|Nimble|+|+|+|+|Stream into Nimble Streamer|
|2|Nimble SSL|Nimble|+||||RTMP over SSL|
|3|RTMP Auth|Nimble|+||||Target type="RTMP authentication" user+password|
|4|URL Auth|Nimble|+||||Target type="Default", URL-based authentication with "rtmpauth="|
|5|RTSP Auth|Nimble|||+||Standard RTSP authentication user+password|
|6|Nimble streamid|Nimble||+|||Test SRT streamid parameter|
|7|SRT passphrase|Nimble||+|||Test SRT encryption|
|8|Stream pause|Nimble|+|+|+||During broadcast, long tap on Start sets the stream on pause. Check that video and audio are in sync after these pauses.|
|9|Video-only|Nimble|+|+|+||Set all connections into video-only mode|
|10|Audio-only|Nimble|+|+||+|Set connections into audio-only mode|
|11|Full audio-only capture|Nimble|+|+|+|+|Settings / Audio / Audio-only capture disables video preview and sends audio-only streams|
|12|HEVC to Nimble|Nimble|+|+|+|+|Check if H.265 is delivered and played|
|13|IPv6|Nimble||+|||make sure IPv6 delivery works|
|14|Endurance test|Nimble|+|+||+|Make it sweat! Run 3 simultaneous connections for at least 1 hour without stopping, periodically set pauses, switch cameras etc.|
|15|Basic Wowza|Wowza|+|+|+||Stream into Wowza Streaming Engine|
|16|RTMP Auth|Wowza|+||||Wowza Engine with Target type="RTMP authentication"|
|17|Wowza SSL|Wowza|+||||RTMP over SSL|
|18|Wowza HEVC|Wowza|+|+|+||Check if HEVC is delivered and played via Wowza Engine|
|19|Wowza Cloud|Wowza Cloud|+|+|+||Stream into Wowza Streaming Cloud|
|20|Cloud RTMP Auth|Wowza Cloud|+||||Wowza Cloud with Target type="RTMP authentication"|
|21|YouTube|YouTube Live|+||||YouTube has its specific requirements for ingest|
|22|Facebook|Facebook Live|+||||Facebook works only via RTMPS|
|23|Twitch|Twitch|+||||Twitch is easy to stream|
|24|Periscope|Periscope|+||||Use Target type="Periscope"|
|25|Limelight Auth|Limelight|+||||Limelight authentication is tested via Dacast web service, use Target type="Limelight"|
|26|Akamai Auth|Akamai|+||||Akamai authentication is tested via Dacast web service, use Target type="Akamai"|
|27|SRTMini streamid|SRTMiniServer||+|||Test SRT streamid parameter with SRTMiniServer|
|28|Basic vMix|vMix||+|||Stream into vMix|
|29|SRT OBS|OBS||+|||Stream into Open Broadcaster Software OBS Studio media source|
|30|Basic SRT|srt-live-transmit||+|||Use srt-live-transmit official reference tool from SRT Alliance|
|31|Stransmit streamid|srt-live-transmit||+|||Test SRT streamid parameter|
|32|SRT passphrase|srt-live-transmit||+|||Test SRT encryption|
|33|HEVC SRT|srt-live-transmit||+|||Check if H.265/HEVC is delivered and played|
|34|RIST|ristreceiver||||+|ristreceiver is an official reference tool from libRIST library|
|35|HEVC RIST|ristreceiver||||+|Check if HEVC is delivered via ristreceiver and played|
|36|RIST auth|ristreceiver||||+|Test RIST with password|
|37|RIST Main|ristreceiver||||+|RIST Main profile|
|38|RIST Simple|ristreceiver||||+|RIST Simple profile|
