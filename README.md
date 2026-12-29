# OCR models

Unchanged copies of open models for text recognition, so that a build does not depend on several hosts. The files are in the [releases](../../releases).

| File | SHA-256 | Source |
| --- | --- | --- |
| `PP-OCRv6_small_det.onnx` | `d73e0058b7a8086bbd57f3d10b8bcd4ff95363f67e06e2762b5e814fe9c9410e` | [PaddlePaddle/PP-OCRv6_small_det_onnx](https://huggingface.co/PaddlePaddle/PP-OCRv6_small_det_onnx/tree/28fe5895c24fd108c19eb3e8479f4ab385fbfc62), `inference.onnx` |
| `latin_PP-OCRv5_mobile_rec.onnx` | `b20bd37c168a570f583afbc8cd7925603890efbcdc000a59e22c269d160b5f5a` | [RapidAI/RapidOCR v3.10.0](https://www.modelscope.cn/models/RapidAI/RapidOCR/resolve/v3.10.0/onnx/PP-OCRv5/rec/latin_PP-OCRv5_rec_mobile.onnx), `latin_PP-OCRv5_rec_mobile.onnx` |

Only the names of the files were changed.

## License

[Apache License 2.0](LICENSE). The models come from [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR), and the rights to them belong to Baidu and the PaddleOCR authors. [RapidOCR](https://github.com/RapidAI/RapidOCR) converted the second one to ONNX. This copy has no connection to these projects.
