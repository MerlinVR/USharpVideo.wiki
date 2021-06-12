# RTSP Streaming

RTSP is a streaming protocol that allows very low latency (usually 1 second or less) video and audio streaming into VRChat. RTSP is not to be mistaken for RTMP which can also stream into VRC, but has a much higher latency of usually >10 seconds. Which is not acceptable for many use cases.

## Using a preset RTSP stream with low latency
There are services that provide an already-setup server for RTSP streaming already such as VRCDN and Topazchat. It is recommended that you use the video player setups that they provide, but it is possible to input the RTSP link they provide into the stream player and use them the same though USharpVideo if you wish.

The only thing that you need to do in these cases is make sure that the `Low Latency Stream` check box is enabled on the U# video player.

## Spinning up your own RTSP server
todo :)