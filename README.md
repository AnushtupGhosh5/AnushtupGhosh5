<h1><img src="./assets/profile-cover.webp" width="100%" alt="Anushtup Ghosh — Applied machine learning, computer vision, and robotics."></h1>

**Computer vision researcher at Jadavpur University**

I work on medical image analysis at the CMATER Laboratory with Prof. Ram Sarkar. Previously at Yukin AI, I worked on multi-object tracking and pose estimation for sports video.

**[Portfolio ↗](https://anushtup.com)** &nbsp; / &nbsp; [LinkedIn ↗](https://www.linkedin.com/in/anushtup-ghosh-criptiv/) &nbsp; / &nbsp; [Email](mailto:anushtupghosh5@gmail.com)

## DAME-Net research

**A mixture-of-experts model for skin lesion classification.** Five expert branches make predictions. A disagreement-aware router learns how much to weight each one for a given image.

> **Best Paper Award** · INSPECT 2026, IIT Patna

```mermaid
---
config:
  flowchart:
    rankSpacing: 18
    padding: 8
---
flowchart LR
    Image(["Input image"]) --> Backbone["Shared CNN"]
    Backbone --> Experts["Five experts"]
    Image -. RGB view .-> Experts
    Experts --> Fusion(["Prediction"])

    classDef input fill:#f2e5f5,stroke:#a24689,color:#24112b
    classDef process fill:#e8d3ed,stroke:#a24689,color:#24112b
    classDef output fill:#74275f,stroke:#bb6ca2,color:#ffffff
    class Image input
    class Backbone,Experts process
    class Fusion output
    linkStyle default stroke:#a76a99,stroke-width:2px
```

[Research code](https://github.com/AnushtupGhosh5/DAMENet) · [Full architecture](https://github.com/AnushtupGhosh5/DAMENet/blob/main/ARCHITECTURE_DIAGRAM.md) · [Experiment results](https://github.com/AnushtupGhosh5/DAMENet/blob/main/RESULTS.md)

## Ongoing research

**Computational pathology**\
Separating individual nuclei in histology images and classifying their cell types.

**Structural crack localization**\
Estimating crack locations from structural response measurements with Prof. Sreoshi Das.

## Selected projects

**Autonomous UAV perception** · ISRO Robotics Challenge\
Led development of the perception pipeline, using saliency and feature matching on a Raspberry Pi 5 with a Hailo accelerator.

**[VanCure](https://anushtup.com/projects/parkinsons-detection)** · Motion sensing for Parkinson’s screening research\
Studied screening methods using IMU data. The project earned the TDK Partner Award at Hult Prize Japan Nationals and the Outstanding Presentation Award at the Tokyo Global Innovation Challenge.

**MusePilot** · Browser-based music creation\
Built a tool that turns humming into an editable melody. First prize at Jadavpur University’s Hack N Pitch.

[Browse repositories ↗](https://github.com/AnushtupGhosh5?tab=repositories)

## Recognition & toolkit

<details>
<summary><strong>Recognition</strong></summary>

- Top 10 finalist · Red Bull Basement Japan
- Finalist · IIT Bombay Techfest Geo-AI
- Winner · Syrotech MVP Hackathon

</details>

<details>
<summary><strong>Technical toolkit</strong></summary>

- **Machine learning and vision** · Python, PyTorch, TensorFlow, OpenCV, ONNX
- **Software** · C++, TypeScript, FastAPI, Next.js, Node.js
- **Systems and embedded AI** · Linux, Docker, Raspberry Pi, Hailo, ESP32

</details>
