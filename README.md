# Jevint Felixciano

Computer Science graduate and independent researcher in optimization, building practical software across applied AI, computer vision, machine learning, and interactive systems.

I enjoy turning ambiguous requirements into working systems: defining the problem, implementing the core workflow, testing the parts most likely to fail, and communicating the results clearly.

My portfolio spans university and self-directed work, ranging from source-linked search tools to mathematical optimization research with formal proofs. The projects presented here are refined editions, with private material, generated output, and assets not licensed for redistribution removed.

## Featured research

**[Finite Menus of Spectral Subspaces](https://github.com/Jevintlie/finite-spectral-menus)**

Suppose you must choose two measurement subspaces before you know the resource price. Once the price is known, you can use the cheaper one. How close can those two choices get to the best pair anyone could have picked?

On a synthetic 128-dimensional instance, the pair in the paper has worst-case regret **within 0.006% of the best possible pair**. The proof covers every price in the interval. You can inspect the two saved presets, the numerical certificate, and the Lean theorem behind that sentence. [Paper (PDF)](https://github.com/Jevintlie/finite-spectral-menus/releases/download/v1.1.1/main.pdf) · [Zenodo preprint](https://doi.org/10.5281/zenodo.24867283) · [Proof of the bound](https://github.com/Jevintlie/finite-spectral-menus/blob/v1.1.1/formal/GridMenu.lean)

## Applied AI and data

| Project | What you can inspect |
| --- | --- |
| [**University Programme RAG MCP Server**](https://github.com/Jevintlie/rag-mcp-server) | A source-linked retrieval service that validates university programme records against JSON Schema, indexes them in ChromaDB, and exposes them through MCP search tools. Includes deterministic ingestion, offline tests, and configurable data paths. |
| [**Student Dropout and Academic Success Prediction**](https://github.com/Jevintlie/student-dropout-ml) | A leakage-aware multiclass benchmark for predicting dropout, continued enrollment, and graduation. It uses class weighting and resampling within training folds, documents dataset provenance, and explains the limits of using these results for student-level decisions. |
| [**Privacy-Aware Video Processing Pipeline**](https://github.com/Jevintlie/opencv-video-pipeline) | A reusable OpenCV command-line pipeline for video enhancement, face anonymization, compositing, transitions, and branded output. Refactored from group coursework into image operations that can be tested without the original private footage. |

## Software and design

| Project | What you can inspect |
| --- | --- |
| [Snakie](https://github.com/Jevintlie/Snakie) | A ScalaFX desktop game with difficulty modes and persistent scores. The game logic can be tested independently of the interface. |
| [Zephyrus G14 Product Study](https://jevintlie.github.io/ROG/) | A responsive product microsite with original CSS artwork, built with semantic HTML, CSS, and vanilla JavaScript. [Source](https://github.com/Jevintlie/ROG) |
| [Smart Vehicle Performance System](https://github.com/Jevintlie/smart-vehicle-performance-system) | Traces a vehicle telemetry concept from requirements and UX decisions to cloud services and UML models. The case study identifies my leadership and individual contributions within the group project. |

I care about what someone else can check after the demo is over. In these projects that means keeping data provenance visible, testing the parts that can fail, and documenting the limits alongside the results.

## Technical focus

`Python` · `Lean 4` · `Scala` · `JavaFX / ScalaFX` · `JavaScript` · `HTML / CSS` · `OpenCV` · `scikit-learn` · `XGBoost` · `ChromaDB` · `MCP / JSON-RPC` · `UML` · `Git`
