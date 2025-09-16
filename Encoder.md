# Encoder

The HLS.ai encoder is currently provided as an **OpenH264 demo**.  
It generates synthetic frames, encodes them into H.264, wraps them into `.ts` packets, and outputs a playable transport stream.

---

## 🔧 Build Instructions
```bash
cd encoder
mkdir build && cd build
cmake ..
make
./openh264_demo
