## Stop tests and clear console  
```JS
window.rawWsMseTestStop(); 
```
```JS
document.getElementById("rawWsVideo").remove(); 
```
```JS
console.clear();
```

## Start video from predefined host 
  
```JS
(() => {
    //const WS_URL = "wss://localnet3.focust.io:6443/websocket_connect?srvid=1&code=nSzfrRQeVQuTaDDgH8rg&sock_addr=1640677507078";
	//const WS_URL = "wss://localnet3.focust.io:6443/websocket_connect?srvid=1&code=nSzfrRQeVQuTaDDgH8rg&sock_addr=1636382539792";
	const WS_URL = "wss://test01.focust.io:6443/websocket_connect?srvid=1&code=nSzfrRQeVQuTaDDgH8rg&sock_addr=9869834848468";
        //const WS_URL = "wss://test01.focust.io:6443/websocket_connect?srvid=1&code=nSzfrRQeVQuTaDDgH8rg&sock_addr=9865539881172";
	
    const MIME = 'video/mp4; codecs="avc1.42E01E"';

    const KEEP_BEHIND_SECONDS = 30;
    //const LIVE_DELAY = 0.5;
    //const MAX_LIVE_DELAY = 1.0;
	const LIVE_DELAY = 20.0;
	const MAX_LIVE_DELAY = 25.0;

    if (window.rawWsMseTestStop) {
        window.rawWsMseTestStop();
    }

    let video = document.getElementById("rawWsVideo");

    if (!video) {
        video = document.createElement("video");
        video.id = "rawWsVideo";
        video.autoplay = true;
        video.muted = true;
        video.controls = true;

        video.style.width = "100%";
        video.style.maxWidth = "1200px";
        video.style.background = "black";

        document.body.prepend(video);
    }

    const mediaSource = new MediaSource();

    let sourceBuffer = null;
    let socket = null;

    const queue = [];
    const recentChunks = [];

    let receivedMessages = 0;
    let totalReceived = 0;
    let initialSeekDone = false;
    let stopped = false;

    video.src = URL.createObjectURL(mediaSource);

    function dumpRecentChunks() {
        if (recentChunks.length < 1) {
            return;
        }

        console.log(
            "Dumping last WebSocket chunks:",
            recentChunks.map(x => x.byteLength)
        );

        const blob = new Blob(
            recentChunks,
            {
                type: "application/octet-stream"
            }
        );

        const url = URL.createObjectURL(blob);

        const a = document.createElement("a");
        a.href = url;
        a.download = "last_5_chunks.bin";

        document.body.appendChild(a);
        a.click();
        a.remove();

        setTimeout(
            () => URL.revokeObjectURL(url),
            1000
        );
    }

    function stopTest() {
        if (stopped) {
            return;
        }

        stopped = true;

        if (
            socket &&
            (
                socket.readyState === WebSocket.OPEN ||
                socket.readyState === WebSocket.CONNECTING
            )
        ) {
            socket.close();
        }

        console.log("Test stopped");
    }

    window.rawWsMseTestStop = stopTest;

    function appendNext() {
        if (stopped) {
            return;
        }

        if (!sourceBuffer) {
            return;
        }

        if (sourceBuffer.updating) {
            return;
        }

        if (queue.length < 1) {
            return;
        }

        const data = queue.shift();

        try {
            console.log(
                "appendBuffer:",
                data.byteLength,
                "bytes"
            );

            sourceBuffer.appendBuffer(data);
        }
        catch (e) {
            console.error(
                "appendBuffer ERROR:",
                e
            );

            console.log(
                "data size:",
                data.byteLength
            );

            dumpRecentChunks();
            stopTest();
        }
    }

    function removeOldBufferIfNeeded() {
        if (!sourceBuffer) {
            return false;
        }

        if (sourceBuffer.updating) {
            return false;
        }

        if (sourceBuffer.buffered.length < 1) {
            return false;
        }

        if (video.currentTime <= KEEP_BEHIND_SECONDS) {
            return false;
        }

        const bufferedStart = sourceBuffer.buffered.start(0);
        const removeEnd = video.currentTime - KEEP_BEHIND_SECONDS;

        if (removeEnd <= bufferedStart) {
            return false;
        }

        console.log(
            "Removing old buffer:",
            bufferedStart,
            "->",
            removeEnd
        );

        try {
            sourceBuffer.remove(
                bufferedStart,
                removeEnd
            );

            return true;
        }
        catch (e) {
            console.error(
                "SourceBuffer.remove ERROR:",
                e
            );

            return false;
        }
    }

    mediaSource.addEventListener(
        "sourceopen",
        () => {
            console.log("MediaSource OPEN");

            if (!MediaSource.isTypeSupported(MIME)) {
                console.error(
                    "MIME not supported:",
                    MIME
                );

                return;
            }

            sourceBuffer = mediaSource.addSourceBuffer(MIME);
            sourceBuffer.mode = "segments";

            console.log("SourceBuffer CREATED");

            sourceBuffer.addEventListener(
                "updateend",
                () => {
                    const ranges = [];

                    for (
                        let i = 0;
                        i < sourceBuffer.buffered.length;
                        ++i
                    ) {
                        ranges.push(
                            {
                                start: sourceBuffer.buffered.start(i),
                                end: sourceBuffer.buffered.end(i)
                            }
                        );
                    }

                    if (sourceBuffer.buffered.length > 0) {
                        const bufferedEnd = sourceBuffer.buffered.end(sourceBuffer.buffered.length - 1);
                        const delay = bufferedEnd - video.currentTime;

                        console.log(
                            "currentTime:",
                            video.currentTime,
                            "bufferedEnd:",
                            bufferedEnd,
                            "delay:",
                            delay
                        );

                        if (
                            initialSeekDone &&
                            delay > MAX_LIVE_DELAY
                        ) {
                            video.currentTime = Math.max(
                                sourceBuffer.buffered.start(sourceBuffer.buffered.length - 1),
                                bufferedEnd - LIVE_DELAY
                            );

                            console.log(
                                "Jump to live edge:",
                                video.currentTime
                            );
                        }
                    }

                    if (
                        !initialSeekDone &&
                        sourceBuffer.buffered.length > 0
                    ) {
                        initialSeekDone = true;

                        const bufferedEnd = sourceBuffer.buffered.end(sourceBuffer.buffered.length - 1);

                        video.currentTime = Math.max(
                            sourceBuffer.buffered.start(sourceBuffer.buffered.length - 1),
                            bufferedEnd - LIVE_DELAY
                        );
                    }

                    if (video.paused) {
                        video.play().catch(
                            e => console.warn(
                                "video.play() failed:",
                                e
                            )
                        );
                    }

                    if (removeOldBufferIfNeeded()) {
                        return;
                    }

                    appendNext();
                }
            );

            sourceBuffer.addEventListener(
                "error",
                e => {
                    console.error(
                        "SourceBuffer ERROR:",
                        e
                    );

                    dumpRecentChunks();
                    stopTest();
                }
            );

            socket = new WebSocket(WS_URL);
            socket.binaryType = "arraybuffer";

            socket.onopen = () => {
                console.log(
                    "WebSocket CONNECTED"
                );
            };

            socket.onmessage = event => {
                if (!(event.data instanceof ArrayBuffer)) {
                    console.warn(
                        "Unexpected WebSocket data:",
                        typeof event.data
                    );

                    return;
                }

                ++receivedMessages;
                totalReceived += event.data.byteLength;

                console.log(
                    "WS:",
                    receivedMessages,
                    "size:",
                    event.data.byteLength,
                    "total:",
                    totalReceived
                );

                recentChunks.push(event.data);

                if (recentChunks.length > 5) {
                    recentChunks.shift();
                }

                queue.push(event.data);

                appendNext();
            };

            socket.onerror = e => {
                console.error(
                    "WebSocket ERROR:",
                    e
                );
            };

            socket.onclose = e => {
                console.warn(
                    "WebSocket CLOSED:",
                    e
                );
            };
        }
    );

    video.addEventListener(
        "loadedmetadata",
        () => {
            console.log(
                "VIDEO loadedmetadata",
                {
                    width: video.videoWidth,
                    height: video.videoHeight,
                    duration: video.duration
                }
            );
        }
    );

    video.addEventListener(
        "waiting",
        () => {
            console.log(
                "VIDEO WAITING",
                {
                    currentTime: video.currentTime,
                    buffered: Array.from(
                        {
                            length: video.buffered.length
                        },
                        (_,i) => ({
                            start: video.buffered.start(i),
                            end: video.buffered.end(i)
                        })
                    )
                }
            );
        }
    );

    video.addEventListener(
        "error",
        () => {
            console.error(
                "VIDEO ERROR",
                video.error
                    ? {
                        code: video.error.code,
                        message: video.error.message
                    }
                    : null
            );
        }
    );

    console.log(
        "RAW WebSocket -> MSE test initialized"
    );
})();
```