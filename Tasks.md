1. - [x] Threading model? (sync vs async plugins) - Mikhail
2. - [x] Multi-channel input (batch inference on frames combined from multiple sources) - Mikhail
3. - [ ] Add object-classification inference - Mikhail
4. - [ ] Plugins granularity? (single inference plugin vs multiple)
5. - [ ] App to measure FPS per channel, CPU usage, GPU engines usage on workloads with
  * parameters variations:
      * Different models from zoo
      * Model precision – 8, 16, 32
      * Number input channels
      * Input resolution, frame rate, codec
      * Inference batch size
      * Inference every Nth frame, skip other frames or run object tracking 
      * CPU/GPU decode
      * CPU/GPU inference
6. - [ ] crop/CRC/scaling will be supported by Inference Engine starting ww33
7. - [ ] Which plugins to use for HW decoding/encoding – vaapi or mediasdk?
8. - [ ] Zero-copy through the whole pipeline running on GPU: decode->vpp->inference
9. - [ ] Check input from RTSP camera(s) with h264 encoding
10. - [ ] Check pipeline with encoding to file and RTSP output
11. - [ ] ITT tracing
12. - [ ] Performance analysis
13. - [ ] Docker files with all dependencies
