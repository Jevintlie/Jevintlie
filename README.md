# Jevint Felixciano

Computer science graduate and independent researcher in optimization. My software projects span applied AI, computer vision, machine learning, and interactive systems.

I enjoy turning ambiguous requirements into working software by defining the core workflow and testing the parts most likely to fail. My university and self-directed projects range from source-linked search tools to a research paper with proofs you can check.

## Featured research

**[Finite Menus of Spectral Subspaces](https://github.com/Jevintlie/finite-spectral-menus)**

Suppose you must choose two measurement subspaces before you know the resource price. Once the price is known, you can use the cheaper one. How close can those two choices get to the best pair anyone could have picked?

On a synthetic 128-dimensional instance, the pair in the paper has worst-case regret **within 0.006% of the best possible pair**. The proof covers every price in the interval. You can inspect the two saved presets, the numerical certificate, and the Lean theorem behind that sentence. [Paper (PDF)](https://github.com/Jevintlie/finite-spectral-menus/releases/download/v1.1.1/main.pdf) · [Zenodo preprint](https://doi.org/10.5281/zenodo.24867283) · [Proof of the bound](https://github.com/Jevintlie/finite-spectral-menus/blob/v1.1.1/formal/GridMenu.lean)

## Applied AI and data

### [University Programme RAG MCP Server](https://github.com/Jevintlie/rag-mcp-server)

A prospective student asking about annual fees needs a different part of a programme page than someone asking which modules run in Year 2. For my capstone, I built the retrieval service behind a university-enquiry assistant. I kept the source URL with each programme record and indexed the content by section and year. The offline tests show how those two questions turn into different search filters. [Query-routing tests](https://github.com/Jevintlie/rag-mcp-server/blob/6c0ac9b1a1dbb6d6a9e225dc2a70af7d6f89c709/tests/test_search.py)

### [Student Dropout and Academic Success Prediction](https://github.com/Jevintlie/student-dropout-ml)

My coursework prototype oversampled the data before cross-validation. That could let a validation student's data influence the synthetic examples used for training. I rebuilt the pipeline so resampling happens inside each training fold and set aside 20% of the data for a final test. On that holdout, the published quick run scored 0.703 macro F1 for random forest and 0.692 for logistic regression, giving equal weight to dropout, continued enrollment, and graduation. [Evaluation code](https://github.com/Jevintlie/student-dropout-ml/blob/90e69366860b205f5b35f42bda3c4f74ff3f8c23/student_dropout_predictor.py) · [Recorded scores](https://github.com/Jevintlie/student-dropout-ml/blob/90e69366860b205f5b35f42bda3c4f74ff3f8c23/artifacts/metrics.csv)

### [Privacy-Aware Video Processing Pipeline](https://github.com/Jevintlie/opencv-video-pipeline)

A face detector can miss a frame even when the face is visible on either side of it. In the OpenCV pipeline from a group project I led, the blur step checks the preceding and following frames when the current frame has no detections. In the test, two face regions appear before the gap, only one has a nearby match afterward, and only that region is carried forward for blurring. [Face-smoothing test](https://github.com/Jevintlie/opencv-video-pipeline/blob/c82a90aadcec5dcdd4c4123014b6b18068082e11/tests/test_video_pipeline.py)

## Software and design

- **[Snakie](https://github.com/Jevintlie/Snakie)** is a ScalaFX desktop game with difficulty modes and persistent scores. The game logic can be tested independently of the interface.
- **[Zephyrus G14 Product Study](https://jevintlie.github.io/ROG/)** is a responsive product microsite with original CSS artwork, built with semantic HTML, CSS, and vanilla JavaScript. [Source](https://github.com/Jevintlie/ROG)
- **[Smart Vehicle Performance System](https://github.com/Jevintlie/smart-vehicle-performance-system)** traces a vehicle telemetry concept from requirements and UX decisions to cloud services and UML models. The case study identifies my leadership and individual contributions within the group project.

I care about what someone else can check after the demo is over. In these projects that means keeping data provenance visible, testing the parts that can fail, and documenting the limits alongside the results.
