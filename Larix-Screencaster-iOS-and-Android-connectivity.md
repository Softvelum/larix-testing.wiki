Here is a regression testing plan of [Larix Screencaster](https://softvelum.com/larix/) application. This test plan is applicable for Screencaster on both iOS and Android.
This is similar to testing the Broadcaster but some tests are not there. Some features are not applicable here, some product targets are skipped for the sake of simplicity.

* Larix is set to stream in H.264 unless otherwise is specified.
* Plus (+) symbol means this test is performed via this protocol. If the cell is empty, the test is not run.
* Target app is the receiving software which this test is run with.
* We use [Larix Grove](https://softvelum.com/larix/grove/) for easier setup of connections' details on testers' devices.
* Each test is run for 5 minutes unless otherwise is specified: we test if the connection is established and the content is delivered.
* No authentication is set by default, unless otherwise is specified in tests.

### Full regression test
|#|Feature&nbsp;Test&nbsp;Name|Target&nbsp;Application|RTMP|SRT|RTSP|RIST|Comments|
|---|---|---|:---:|:---:|:---:|:---:|---|
|1|Basic streaming|Nimble|+|+|+|+|Stream into Nimble Streamer|
|2|HEVC to Nimble|Nimble|+|+|+||Check if H.265 is delivered and played|
|3|Endurance test|Nimble|+|+||+|Make it sweat! Run 3 simultaneous connections for at least 1 hour without stopping, periodically set pauses, switch cameras etc.|
|4|Basic Wowza|Wowza|+|+|+||Stream into Wowza Streaming Engine|
|5|Wowza Cloud|Wowza Cloud|+|+|+||Stream into Wowza Streaming Cloud|
|6|Basic vMix|vMix||+|||Stream into vMix|
|7|SRT OBS|OBS||+|||Stream into Open Broadcaster Software OBS Studio media source|
