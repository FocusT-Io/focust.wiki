```JS
(() => {
    // =====================================================
    // CONFIGURATION
    // =====================================================

    //const WS_URL = "wss://localnet3.focust.io:6443/websocket_connect?srvid=1&code=nSzfrRQeVQuTaDDgH8rg&sock_addr=1640677507078";
	//const WS_URL = "wss://localnet3.focust.io:6443/websocket_connect?srvid=1&code=nSzfrRQeVQuTaDDgH8rg&sock_addr=1636382539792";
	const WS_URL = "wss://api.focust.io:6443/websocket_connect?srvid=1&code=nSzfrRQeVQuTaDDgH8rg&sock_addr=9869834848468";

    const MIME = 'video/mp4; codecs="avc1.42E01E"';

    // =====================================================
    // CLEAN PREVIOUS TEST
    // =====================================================

    if (window.wsVideoTest) {
        try {
            window.wsVideoTest.stop();
        } catch (e) {
            console.warn(e);
        }
    }

    // =====================================================
    // VIDEO
    // =====================================================

    const video = document.createElement("video");

    video.controls = true;
    video.autoplay = true;
    video.muted = true;
    video.playsInline = true;

    video.style.cssText = `
        position: fixed;
        top: 20px;
        left: 20px;
        width: 640px;
        max-width: 90vw;
        background: black;
        z-index: 999999;
        border: 2px solid blue;
    `;

    document.body.appendChild(video);

    // =====================================================
    // MEDIA SOURCE
    // =====================================================

    const mediaSource = new MediaSource();
    const objectURL = URL.createObjectURL(mediaSource);

    video.src = objectURL;

    let sourceBuffer = null;

    let queue = [];
    let stopped = false;

    let receivedMessages = 0;
    let receivedBytes = 0;

    let appendedMessages = 0;
    let appendedBytes = 0;

    let firstSeekDone = false;

    // =====================================================
    // DIAGNOSTIC ONLY
    // =====================================================

    const recentChunks = [];

    function dumpRecentChunks() {
        if (recentChunks.length === 0) {
            console.warn("No recent chunks to dump");
            return;
        }

        const sizes = recentChunks.map((data) => data.byteLength);

        console.log(
            "Dumping last WebSocket chunks:",
            sizes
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

        setTimeout(() => {
            URL.revokeObjectURL(url);
        }, 1000);
    }

    // =====================================================
    // APPEND
    // =====================================================
	const socket = new WebSocket(WS_URL);

    function appendNext() {
        if (stopped) {
            return;
        }

        if (!sourceBuffer) {
            return;
        }

        if (mediaSource.readyState !== "open") {
            return;
        }

        if (sourceBuffer.updating) {
            return;
        }

        if (queue.length === 0) {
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

            appendedMessages++;
            appendedBytes += data.byteLength;

        } catch (e) {
            console.error(
                "appendBuffer ERROR:",
                e
            );

            console.log(
                "data size:",
                data.byteLength
            );

            dumpRecentChunks();
			socket.close();
        }
    }

    // =====================================================
    // BUFFER INFO
    // =====================================================

    function getBufferedRanges() {
        const result = [];

        if (!sourceBuffer) {
            return result;
        }

        for (
            let i = 0;
            i < sourceBuffer.buffered.length;
            ++i
        ) {
            result.push({
                start: sourceBuffer.buffered.start(i),
                end: sourceBuffer.buffered.end(i)
            });
        }

        return result;
    }

    function handleUpdateEnd() {
        if (stopped) {
            return;
        }

        const ranges = getBufferedRanges();

        console.log(
            "Buffered:",
            ranges,
            "currentTime:",
            video.currentTime
        );

        //
        // Only once:
        // move playback to the beginning of the live buffered range.
        //
        if (
            !firstSeekDone &&
            sourceBuffer.buffered.length > 0
        ) {
            const first =
                sourceBuffer.buffered.start(0);

            console.log(
                "Initial seek:",
                video.currentTime,
                "->",
                first
            );

            video.currentTime = first;
            firstSeekDone = true;
        }

        if (video.paused) {
            video.play().catch((e) => {
                console.warn(
                    "video.play() failed:",
                    e
                );
            });
        }

        appendNext();
    }

    // =====================================================
    // MEDIA SOURCE OPEN
    // =====================================================

    mediaSource.addEventListener(
        "sourceopen",
        () => {
            console.log("MediaSource OPEN");

            if (!MediaSource.isTypeSupported(MIME)) {
                console.error(
                    "Unsupported MIME:",
                    MIME
                );

                return;
            }

            try {
                sourceBuffer =
                    mediaSource.addSourceBuffer(MIME);

                sourceBuffer.mode = "segments";

                sourceBuffer.addEventListener(
                    "updateend",
                    handleUpdateEnd
                );

                sourceBuffer.addEventListener(
                    "error",
                    (e) => {
                        console.error(
                            "SourceBuffer ERROR:",
                            e
                        );

                        // DIAGNOSTIC ONLY
                        dumpRecentChunks();
                    }
                );

                console.log(
                    "SourceBuffer CREATED"
                );

                appendNext();

            } catch (e) {
                console.error(
                    "addSourceBuffer failed:",
                    e
                );
            }
        }
    );

    mediaSource.addEventListener(
        "sourceclose",
        () => {
            console.warn(
                "MediaSource CLOSED"
            );
        }
    );

    mediaSource.addEventListener(
        "sourceended",
        () => {
            console.warn(
                "MediaSource ENDED"
            );
        }
    );

    // =====================================================
    // WEBSOCKET
    // =====================================================

    //const socket = new WebSocket(WS_URL);

    socket.binaryType = "arraybuffer";

    socket.onopen = () => {
        console.log(
            "WebSocket CONNECTED"
        );
    };

    socket.onmessage = (event) => {
        if (stopped) {
            return;
        }

        if (!(event.data instanceof ArrayBuffer)) {
            console.warn(
                "Non binary WebSocket message:",
                event.data
            );

            return;
        }

        receivedMessages++;
        receivedBytes += event.data.byteLength;

        console.log(
            "WS:",
            receivedMessages,
            "size:",
            event.data.byteLength,
            "total:",
            receivedBytes
        );

        //
        // IMPORTANT:
        //
        // NO PARSING
        // NO FILTERING
        // NO MERGING
        //
        // Keep exactly the byte stream/order
        // received from backend.
        //
        queue.push(event.data);

        // =================================================
        // DIAGNOSTIC ONLY
        //
        // Keep the same ArrayBuffer object.
        // No copying, parsing or modification.
        // =================================================

        recentChunks.push(event.data);

        if (recentChunks.length > 5) {
            recentChunks.shift();
        }

        appendNext();
    };

    socket.onerror = (e) => {
        console.error(
            "WebSocket ERROR:",
            e
        );
    };

    socket.onclose = (e) => {
        console.warn(
            "WebSocket CLOSED",
            {
                code: e.code,
                reason: e.reason,
                clean: e.wasClean
            }
        );
    };

    // =====================================================
    // VIDEO EVENTS
    // =====================================================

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
        "playing",
        () => {
            console.log(
                "VIDEO PLAYING",
                {
                    currentTime:
                        video.currentTime,

                    buffered:
                        getBufferedRanges()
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
                    currentTime:
                        video.currentTime,

                    buffered:
                        getBufferedRanges()
                }
            );
        }
    );

    video.addEventListener(
        "error",
        () => {
            console.error(
                "VIDEO ERROR",
                {
                    code:
                        video.error?.code,

                    message:
                        video.error?.message
                }
            );
        }
    );

    // =====================================================
    // DEBUG API
    // =====================================================

    window.wsVideoTest = {
        socket,
        video,
        mediaSource,

        stats() {
            console.log({
                socketState:
                    socket.readyState,

                mediaState:
                    mediaSource.readyState,

                receivedMessages,
                receivedBytes,

                appendedMessages,
                appendedBytes,

                queueLength:
                    queue.length,

                videoTime:
                    video.currentTime,

                videoWidth:
                    video.videoWidth,

                videoHeight:
                    video.videoHeight,

                buffered:
                    getBufferedRanges(),

                videoError:
                    video.error?.message
            });
        },

        // DIAGNOSTIC ONLY
        dumpRecent() {
            dumpRecentChunks();
        },

        stop() {
            stopped = true;
            queue = [];

            try {
                socket.close();
            } catch (e) {
            }

            try {
                video.pause();
                video.removeAttribute("src");
                video.load();
                video.remove();
            } catch (e) {
            }

            try {
                URL.revokeObjectURL(objectURL);
            } catch (e) {
            }

            console.log("Test stopped");
        }
    };

    console.log(
        "RAW WebSocket -> MSE test initialized"
    );
})();
```