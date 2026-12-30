![Roman Hrabkov in Hamburg, Germany](assets/hamburg-skyline.svg)

[Connect on LinkedIn ↗](https://www.linkedin.com/in/romanfloppowski/)

## [Hamburg Quest](https://github.com/romanhrabkov/hamburg-quest)

I built a walking game that turns details of Hamburg’s landmarks into puzzles. Across **three routes and 18 stops**, you’ll trace the curves of the Elbphilharmonie’s roof and count the metal musicians at Beatles-Platz.

**What happens when you lose signal?** After the first full visit, the game and its MapLibre map work offline. The Next.js app saves progress on your device, so you can keep playing without an account or GPS.

[Play Hamburg Quest](https://hamburg-quest.vercel.app/) · [Try a simulated walk](https://github.com/romanhrabkov/hamburg-quest#try-it-in-two-minutes) · [Playwright tests](https://github.com/romanhrabkov/hamburg-quest/tree/main/tests/e2e)

## [Object tracking in drone footage](https://github.com/romanhrabkov/diploma-mvp)

For my software engineering thesis, I collected and annotated aerial images and built a Python application to detect and track objects across video frames. I later added a command-line interface, a Docker image and automated tests.

**Which runtime was faster on CPU?** At 640 px, PyTorch averaged **43.2 ms** per frame against **48.7 ms** for ONNX Runtime. At 1024 px, ONNX Runtime pulled ahead. Both runs used the same YOLOv8s model and synthetic input on an eight-thread Xeon.

[Benchmark results](https://github.com/romanhrabkov/diploma-mvp#onnx-export-and-cpu-benchmark) · [Run with Docker](https://github.com/romanhrabkov/diploma-mvp#docker) · [Test suite](https://github.com/romanhrabkov/diploma-mvp/tree/main/tests)
