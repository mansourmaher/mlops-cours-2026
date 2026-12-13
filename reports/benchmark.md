# Benchmark de latence — german-credit, modèle v10

1000 appels par backend, après 10 appels de chauffe · x86_64 · Python 3.12.15

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 4.170 | 5.693 | 12.342 |
| onnx_python | 0.085 | 0.141 | 0.170 |
| onnx_batch_100 | 0.350 | 0.452 | 0.571 |

Accélération ONNX vs scikit-learn (P50, 1 ligne) : x49.3
