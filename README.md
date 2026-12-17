# VideoSeal browser detector

This repository hosts the detector portion of Meta's [VideoSeal 1.0](https://github.com/facebookresearch/videoseal) 256-bit model for on-demand client-side detection. The [upstream TorchScript weights](https://dl.fbaipublicfiles.com/videoseal/y_256b_img.jit) are distributed under the MIT license. Original SHA-256 is `5c7a4581c36fc6090aafdcfb3999123bae5172a4847f22e2da4e7fd1a39d1e1b`.

Concatenate files detector.onnx.0 through detector.onnx.4 in order. The resulting ONNX opset 17 model is 66,867,911 bytes with SHA-256 `6143a765c7b31f54f1433fb68e56b8c36a2ecbdc49234f48d3bce5a0acce7c14`. Large constants use half-precision storage and are expanded to float32 for inference. Input `pixels` is float RGB in [0,1] with shape [1,3,256,256]. Output `scores` contains one detection logit followed by 256 message logits. The embedding model is excluded.

Watermark detection alone cannot authenticate origin. See [the authors' paper](https://arxiv.org/abs/2412.09492).
