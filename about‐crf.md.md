CRF stands for Constant Rate Factor. CRF is the primary quality/size control setting for h.265 and h.264 encoders. It adjusts the trade-off between **file size** and **visual quality** by dynamically allocating bits where needed. It's on by default, and is a major contributor to the size savings from h.265.

CRF is **not the same as bitrate**. It adapts per scene, saving space in simpler frames while preserving detail in complex ones.

Read more in the [FFmpeg documentation](https://trac.ffmpeg.org/wiki/Encode/H.265#FinalCutandApplestuffcompatibility)