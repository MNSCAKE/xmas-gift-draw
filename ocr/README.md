# 照片辨識用的檔案

都在瀏覽器裡執行，照片不會上傳。

| 檔案 | 來源 | 授權 |
| --- | --- | --- |
| `det.ort`、`rec.onnx`、`dict.txt` | PaddleOCR PP-OCRv5 mobile，取自 npm `pdfmarkdown-ppocrv5-models` 1.0.0 | Apache-2.0 |
| `esearch-ocr.js` | npm `esearch-ocr` 8.5.2 | Apache-2.0 |
| `ort.wasm.min.js`、`ort-wasm-simd-threaded.*` | npm `onnxruntime-web` 1.20.1 | MIT |

改動過的地方：`dict.txt` 刪掉第 2 行的空行，讓字碼對齊；`esearch-ocr.js` 在沒有 `SharedArrayBuffer` 的瀏覽器也能執行。
