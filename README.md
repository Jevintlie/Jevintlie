# Jevint Felixciano

Computer science graduate and independent researcher in optimization. My software projects span applied AI, computer vision, machine learning, and interactive systems.

I enjoy turning ambiguous requirements into working software by defining the core workflow and testing the parts most likely to fail. My university and self-directed projects range from source-linked search tools to a research paper with proofs you can check. For the public portfolio, I removed private material and assets I didn't have permission to redistribute.

## Featured research

**[Finite Menus of Spectral Subspaces](https://github.com/Jevintlie/finite-spectral-menus)**

Suppose you must choose two measurement subspaces before you know the resource price. Once the price is known, you can use the cheaper one. How close can those two choices get to the best pair anyone could have picked?

On a synthetic 128-dimensional instance, the pair in the paper has worst-case regret **within 0.006% of the best possible pair**. The proof covers every price in the interval. You can inspect the two saved presets, the numerical certificate, and the Lean theorem behind that sentence. [Paper (PDF)](https://github.com/Jevintlie/finite-spectral-menus/releases/download/v1.1.1/main.pdf) · [Zenodo preprint](https://doi.org/10.5281/zenodo.24867283) · [Proof of the bound](https://github.com/Jevintlie/finite-spectral-menus/blob/v1.1.1/formal/GridMenu.lean)

## Applied AI and data

| Project | What you can inspect |
| --- | --- |
| [University Programme RAG MCP Server](https://github.com/Jevintlie/rag-mcp-server) | Follow a university programme page from ingestion and schema validation into a ChromaDB index and a source-linked search result. |
| [Student Dropout and Academic Success Prediction](https://github.com/Jevintlie/student-dropout-ml) | Compare class weighting and resampling in a multiclass benchmark designed to keep evaluation data out of training. |
| [Privacy-Aware Video Processing Pipeline](https://github.com/Jevintlie/opencv-video-pipeline) | Tested OpenCV operations for face anonymization, enhancement, and compositing, adapted from group coursework. |

## Software and design

- **[Snakie](https://github.com/Jevintlie/Snakie)** is a ScalaFX desktop game with difficulty modes and persistent scores. The game logic can be tested independently of the interface.
- **[Zephyrus G14 Product Study](https://jevintlie.github.io/ROG/)** is a responsive product microsite with original CSS artwork, built with semantic HTML, CSS, and vanilla JavaScript. [Source](https://github.com/Jevintlie/ROG)
- **[Smart Vehicle Performance System](https://github.com/Jevintlie/smart-vehicle-performance-system)** traces a vehicle telemetry concept from requirements and UX decisions to cloud services and UML models. The case study identifies my leadership and individual contributions within the group project.

I care about what someone else can check after the demo is over. In these projects that means keeping data provenance visible, testing the parts that can fail, and documenting the limits alongside the results.
