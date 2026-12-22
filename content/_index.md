+++
title = "Jie-Ying Lee 李杰穎"
name = "Jie-Ying Lee"
name_zh = "李杰穎"
avatar = "images/avatar.png"
roles = ["Ph.D. Student @ NYCU CS", "Software Engineer @ Google Pixel Camera"]
email = "jieying.lee.jay@gmail.com"
interests = "Robot learning, multimodal sensing, VLM agents, and 3D computer vision."

[[links]]
  label = "CV"
  url = "https://mozilla.github.io/pdf.js/web/viewer.html?file=https://raw.githubusercontent.com/jayin92/CV/main/cv.pdf"
[[links]]
  label = "Scholar"
  url = "https://scholar.google.com/citations?view_op=list_works&hl=en&user=mKB6voEAAAAJ"
[[links]]
  label = "LinkedIn"
  url = "https://www.linkedin.com/in/jayinnn/"
[[links]]
  label = "GitHub"
  url = "https://github.com/jayin92"
[[links]]
  label = "X"
  url = "https://x.com/jayinnn"
[[links]]
  label = "Threads"
  url = "https://threads.com/@jayinnn"
[[links]]
  label = "Blog"
  url = "https://blog.jayinnn.dev/"

[[affiliations]]
  name = "Google"
  logo = "images/logos/google.png"
  titles = ["SWE (2025 – Present)"]
[[affiliations]]
  name = "NYCU"
  logo = "images/logos/nycu.png"
  titles = ["Ph.D. Student (2025 – Jan. 2027, withdrawing)", "Student Researcher (2023 – Present)", "B.S. in Computer Science (2021 – 2025)"]
[[affiliations]]
  name = "ETH Zurich"
  logo = "images/logos/eth.png"
  titles = ["Exchange Student (2024 – 2025)"]
+++

I'm a Ph.D. student in [Computer Science](https://www.cs.nycu.edu.tw/?locale=en) at National Yang Ming Chiao Tung University (withdrawing in Jan. 2027), working with [Prof. Yu-Lun Liu](https://yulunalexliu.github.io/), and a Software Engineer on Google's Pixel Camera Team. I have also been fortunate to collaborate with [Prof. Wei-Chiu Ma](https://www.cs.cornell.edu/~weichiu/) (Cornell) on agentic visual art generation, and with [Prof. Jia-Bin Huang](https://jbhuang0604.github.io/)'s group (UMD) on 4D scene reconstruction from satellite imagery.

In my PhD, I want to study how a robot's senses and past experience shape the world it perceives, its *Umwelt*, and what it chooses to do next. My starting point is **self-onboarding**: a robot's ability to make sense of a new sensor through its own actions and integrate it into a unified belief, without human intervention. This matters most where humans cannot teach robots, such as the deep ocean or outer space.

I received my B.S. in Computer Science from National Yang Ming Chiao Tung University, with an exchange semester at ETH Zurich. My industry experience includes a full-time Software Engineer role and an internship at Google (Pixel Camera Team), and internships at Microsoft and Appier.

**I am applying to PhD programs this cycle (Fall 2027 intake) and am actively seeking research collaborations.** If you are interested in working with me, don't hesitate to reach out.

{{< affiliations >}}

## Publications

{{< publication-with-teaser
    image="/images/publications/skyfallgs-teaser.png"
    video="/videos/publications/skyfallgs-teaser.mp4"
    title="Skyfall-GS: Synthesizing Immersive 3D Urban Scenes from Satellite Imagery"
    url="https://skyfall-gs.jayinnn.dev/"
    authors="jylee,yrliu,srtsai,wcchang,chwu,jwchan,zjzhao,hubertlin,ylliu"
    venue="ECCV"
    venue-short=""
    year="2026"
    project="https://skyfall-gs.jayinnn.dev/"
    arxiv="https://arxiv.org/abs/2510.15869"
    code="https://github.com/jayin92/skyfall-gs"
    pdf="https://arxiv.org/pdf/2510.15869"
    video-link="https://youtu.be/YRfih-lAmgU"
>}}
Satellite images and a pretrained diffusion model are enough to build city-block-scale 3D scenes you can fly through in real time.

🎬 Featured in <a href="https://www.youtube.com/watch?v=VWdmXlRpL84" target="_blank" rel="noopener noreferrer"><em>This AI Just Fixed Google Earth's Biggest Problem</em></a> by <a href="https://bilawal.ai/" target="_blank" rel="noopener noreferrer">Bilawal Sidhu</a> — <strong>230K+ views</strong> on YouTube.
{{< /publication-with-teaser >}}

{{< publication-with-teaser
    image="/images/publications/boostmvsnerfs-teaser.jpg"
    video="/videos/publications/boostmvsnerfs-teaser.mp4"
    title="BoostMVSNeRFs: Boosting MVS-based NeRFs to Generalizable View Synthesis in Large-scale Scenes"
    url="https://su-terry.github.io/BoostMVSNeRFs/"
    authors="chsu,cyhu,srtsai,jylee,cylin,ylliu"
    equal="chsu,cyhu,srtsai,jylee"
    note="(*Equal Contribution)"
    venue="SIGGRAPH"
    year="2024"
    project="https://su-terry.github.io/BoostMVSNeRFs/"
    arxiv="https://arxiv.org/abs/2407.15848"
    code="https://github.com/Su-Terry/BoostMVSNeRFs"
    video-link="https://www.youtube.com/watch?v=tX4EkFgm0ng"
>}}
Combining multiple cost volumes lets MVS-based NeRFs render large-scale scenes with wider coverage and fewer artifacts.
{{< /publication-with-teaser >}}

{{< publication-with-teaser
    image="/images/publications/brdfusion-teaser.jpg"
    video="/videos/publications/brdfusion-teaser.mp4"
    title="BRDFusion: Physics Meets Generation for Urban Scene Inverse Rendering"
    url="https://shigon255.github.io/brdfusion-page/"
    authors="yrliu,jylee,zhhuang,ylliu,chlin"
    corresponding="ylliu,chlin"
    note="(†Corresponding Author)"
    venue="arXiv"
    venue-short=""
    year="2026"
    project="https://shigon255.github.io/brdfusion-page/"
    arxiv="https://arxiv.org/abs/2606.17049"
    code="https://github.com/shigon255/BRDFusion"
    pdf="https://arxiv.org/pdf/2606.17049"
>}}
Physics-based rendering plus diffusion priors lets you pull materials and lighting out of an urban video, so you can relight it.
{{< /publication-with-teaser >}}

{{< publication-with-teaser
    image="/images/publications/yocausal-teaser.jpg"
    title="YoCausal: How Far is Video Generation from World Model? A Causality Perspective"
    url="https://www.youzhexie.me/papers/YoCausal/index.html"
    authors="yzxie,yhli,jylee,kpzhang,ylliu,zxwang"
    venue="arXiv"
    venue-short=""
    year="2026"
    project="https://www.youzhexie.me/papers/YoCausal/index.html"
    arxiv="https://arxiv.org/abs/2605.30346"
    code="https://github.com/youzhe0305/YoCausal"
>}}
Playing real videos backwards is a free way to test whether video models understand cause and effect.
{{< /publication-with-teaser >}}

{{< publication-with-teaser
    image="/images/publications/pantheon360-teaser.jpg"
    video="/videos/publications/pantheon360-teaser.mp4"
    title="Pantheon360: Taming Digital Twin Generation via 3D-Aware 360° Video Diffusion"
    url="https://koi953215.github.io/pantheon360_page/"
    authors="thchen,yhchen,taotu,jylee,cywu,fzlin,hyzhang,dpaz,xyhuang,ylguo,ylliu,ywang,lren"
    equal="thchen,yhchen"
    corresponding="ylguo,ylliu,ywang"
    note="(*Equal Contribution, †Corresponding Author)"
    venue="CVPR"
    venue-short=""
    year="2026"
    project="https://koi953215.github.io/pantheon360_page/"
    arxiv="https://arxiv.org/abs/2605.25449"
>}}
Caching the scene in 3D keeps 360° video diffusion geometrically consistent, so the model can focus on making digital twins look real.
{{< /publication-with-teaser >}}

{{< publication-with-teaser
    image="/images/publications/spf-teaser.jpg"
    video="/videos/publications/spf-teaser.mp4"
    title="See, Point, Fly: A Learning-Free VLM Framework for Universal Unmanned Aerial Navigation"
    url="https://spf-web.pages.dev/"
    authors="cyhu,yslin,yunalee,chsu,jylee,srtsai,cylin,kwchen,twke,ylliu"
    equal="cyhu,yslin"
    note="(*Equal Contribution)"
    venue="CoRL"
    year="2025"
    project="https://spf-web.pages.dev/"
    arxiv="https://arxiv.org/abs/2509.22653"
    code="https://github.com/Hu-chih-yao/see-point-fly"
    video-link="https://youtu.be/EQPBkNhAuyU"
>}}
Treating navigation as pointing at a spot in the image lets an off-the-shelf VLM fly a drone, with no training.
{{< /publication-with-teaser >}}

{{< publication-with-teaser
    image="/images/publications/lightsout-teaser-input.jpg"
    video="/images/publications/lightsout-teaser-output.jpg"
    hover-labels="Input,Output"
    title="LightsOut: Diffusion-based Outpainting for Enhanced Lens Flare Removal"
    url="https://ray-1026.github.io/lightsout/"
    authors="srtsai,wcchang,jylee,chsu,ylliu"
    venue="ICCV"
    year="2025"
    project="https://ray-1026.github.io/lightsout/"
    arxiv="https://arxiv.org/abs/2510.15868"
    code="https://github.com/Ray-1026/LightsOut-official"
    video-link="https://youtu.be/VNzJ9Z_dJNI"
    demo="https://huggingface.co/spaces/RayTsai-030/LightsOut-demo"
>}}
Lens flare is easier to remove once you outpaint the light source that caused it, even when it is outside the frame.
{{< /publication-with-teaser >}}

{{< publication-with-teaser
    image="/images/publications/aurafusion360-teaser.jpg"
    video="/videos/publications/aurafusion360-teaser.mp4"
    title="AuraFusion360: Augmented Unseen Region Alignment for Reference-based 360° Unbounded Scene Inpainting"
    url="https://kkennethwu.github.io/aurafusion360/"
    authors="chwu,yjchen,yhchen,jylee,bhke,cwtm,ychuang,cylin,mhchen,yylin,ylliu"
    equal="chwu,yjchen"
    note="(*Equal Contribution)"
    venue="CVPR"
    year="2025"
    project="https://kkennethwu.github.io/aurafusion360/"
    arxiv="https://arxiv.org/abs/2502.05176"
    code="https://github.com/kkennethwu/AuraFusion360_official.git"
    video-link="https://www.youtube.com/watch?v=V1_EMXtYhTE"
>}}
Reasoning about depth and occlusion lets a single reference image fill in a 360° scene consistently from every view.
{{< /publication-with-teaser >}}

{{< publication-with-teaser
    image="/images/publications/spectromotion-teaser.jpg"
    video="/videos/publications/spectromotion-teaser.mp4"
    title="SpectroMotion: Dynamic 3D Reconstruction of Specular Scenes"
    url="https://cdfan0627.github.io/spectromotion/"
    authors="cdfan,cwchang,yrliu,jylee,jlhuang,yctseng,ylliu"
    venue="CVPR"
    year="2025"
    project="https://cdfan0627.github.io/spectromotion/"
    arxiv="https://arxiv.org/abs/2410.17249"
    code="https://github.com/cdfan0627/SpectroMotion"
    video-link="https://www.youtube.com/watch?v=yqKLUDIdN9g"
>}}
Adding physically-based shading and deformation to Gaussian splats lets you reconstruct shiny objects that move.
{{< /publication-with-teaser >}}

## Projects

{{< publication-with-teaser
    image="/images/projects/pbr-renderer.jpg"
    title="Physically-based Renderer based on Nori 2"
    url="https://blog.jayinnn.dev/posts/eth-cg24-final-project/"
    authors="jylee,wwang"
    equal="jylee,wwang"
    venue="Computer Graphics, ETH Zurich"
    year="2024"
    blog="https://blog.jayinnn.dev/posts/eth-cg24-final-project/"
    report="https://blog.jayinnn.dev/eth-cg24/project/"
    slides="https://blog.jayinnn.dev/eth-cg24/rendering-competition-slides.pdf"
>}}
Extended the Nori ray tracer in C++ with path tracing, multiple importance sampling, and dielectrics; in a two-person final project, implemented heterogeneous participating media with volumetric path tracing to render a waterfall cave; selected as a finalist in the course rendering competition.
{{< /publication-with-teaser >}}

{{< publication-with-teaser
    image="/images/projects/os-kernel.svg"
    title="Operating System Capstone: Bare-metal Kernel on Raspberry Pi"
    url="https://github.com/jayin92/osc2024/tree/110550088"
    authors="jylee"
    venue="Operating System Capstone, NYCU"
    year="2024"
    code="https://github.com/jayin92/osc2024/tree/110550088"
>}}
Implemented a bare-metal OS kernel in C and assembly for Raspberry Pi 3B+ (ARMv8-A, AArch64) across eight labs.
{{< /publication-with-teaser >}}

{{< publication-with-teaser
    image="/images/projects/p-compiler.svg"
    title="P Language Compiler"
    url="https://github.com/jayin92/NYCU-intro-to-compiler"
    authors="jylee"
    venue="Compiler Design, NYCU"
    year="2024"
    code="https://github.com/jayin92/NYCU-intro-to-compiler"
>}}
Built a complete compiler in C++ for P, a Pascal-like language, using flex and bison.
{{< /publication-with-teaser >}}

## Experience

{{< cv-entry org="CompPhoto Lab, NYCU" role="Student Researcher (part-time since Sep. 2025)" date="Aug. 2023 – Present" >}}
Advised by [Prof. Yu-Lun Liu](https://yulunalexliu.github.io/), working on 3D scene synthesis, generative models for vision, and embodied AI. First author of Skyfall-GS (ECCV 2026); co-first author of BoostMVSNeRFs (SIGGRAPH 2024). Also contributed to work on video diffusion, scene inpainting, dynamic reconstruction, lens-flare removal, and VLM-based aerial navigation (CVPR, ICCV, CoRL), plus inverse rendering and video generation under review.
{{< /cv-entry >}}

{{< cv-entry org="Google" role="Software Engineer, Pixel Camera Team (full-time)" date="Sep. 2025 – Present" >}}
Software Engineer III since Nov. 2026; Software Engineer II, Sep. 2025 – Nov. 2026

- Building on-device perception for computational photography.
- Mentored an intern on real-time camera composition control driven by VLM-generated state machines.
{{< /cv-entry >}}

{{< cv-entry org="Google" role="Software Engineering Intern, Pixel Camera Team" date="Jun. 2024 – Sep. 2024" >}}
Distilled the ViT-B image encoder of the Segment Anything Model (SAM) into MobileNetV4 (22–40× fewer parameters) with feature-level distillation on 1% of SA-1B, staying within 4 mIoU points of the ViT-B teacher at 20 ms latency (8× faster) on a mobile TPU.
{{< /cv-entry >}}

{{< cv-entry org="Microsoft" role="Research & Development Intern, Bing Geocoding" date="Sep. 2023 – Jun. 2024" >}}
Validated the DeepCAL address-parsing model and improved its training pipeline.
{{< /cv-entry >}}

{{< cv-entry org="Appier" role="Backend Engineer Intern" date="Jul. 2023 – Sep. 2023" >}}
Automated per-customer, per-feature cloud cost tracking, reducing a week of manual estimation to under two minutes.
{{< /cv-entry >}}

{{< cv-entry org="IT Center, NYCU CS" role="Teaching Assistant, WWW and System Group" date="Jul. 2022 – Jun. 2025" >}}
Built the backend of the department’s TA contact information system.
{{< /cv-entry >}}

## Education

{{< cv-entry org="National Yang Ming Chiao Tung University" role="Ph.D. Student in Computer Science (Direct-Entry); withdrawing in Jan. 2027" date="Sep. 2025 – Jan. 2027" >}}
{{< /cv-entry >}}

{{< cv-entry org="National Yang Ming Chiao Tung University" role="B.S. in Computer Science; GPA: 4.23/4.3; Ranking: 8/167" date="Sep. 2021 – Jun. 2025" >}}
Relevant courses (A+ unless noted): Deep Learning, Machine Learning (A), Artificial Intelligence, Visual Recognition, Advances in 3D Vision, Computer Vision for UAV Autopilot, Image Processing, Probability, Statistics, Linear Algebra
{{< /cv-entry >}}

{{< cv-entry org="ETH Zurich" role="Exchange Student, Department of Computer Science" date="Sep. 2024 – Feb. 2025" >}}
Courses: Computer Graphics (6.0/6.0), Visual Computing (6.0/6.0), Computer Vision (5.5/6.0) ([blog post](https://blog.jayinnn.dev/posts/eth/))
{{< /cv-entry >}}

## Awards

- **Shun-I Chu Zyxel Scholarship (2024):** One of two NYCU CS students selected each year for academic excellence.
- **[NSTC Research Grant for University Students](https://www.nstc.gov.tw/folksonomy/list/2af9ad9a-1f47-450d-b5a1-2cb43de8290c?l=ch) (2024):** Undergraduate research grant from the National Science and Technology Council, Taiwan, for the project “Unbounded 3D Natural Scene Generation,” advised by Prof. Yu-Lun Liu.
- **[Honorable Mention, NYCU CS Undergraduate Research Competition](https://www.cs.nycu.edu.tw/storage/materials/xeXTWKdsG4IkteKZGx3lxO6WdeZv4Qi0mgaomFJr.pdf) (2024):** BEVGaussian, generating scene-level 3D Gaussians from bird’s-eye-view (BEV) images.
- **Bronze Award, ICPC Asia Taoyuan Regional Contest (2022)**
- **High School Research: Realistic Terrain Generation with GANs:** Turned height maps into realistic terrain and satellite imagery, trained on self-collected elevation and satellite data. Macronix Award, 19th Macronix Science Award (top award; the only recipient in ten years); Second Place, 60th National Primary and High School Science Fair (highest prize awarded); Fourth Prize, 2021 Taiwan International Science Fair. ([code](https://github.com/jayin92/TerrainGAN))

## Service

- **Reviewer:** ECCV 2026, SIGGRAPH Asia 2026, ACCV 2026, WACV 2027, IJCV
- **Teaching Assistant:** [Image and Video Generation](https://github.com/jayin92/Lab4-FlowMatching), NYCU (2025 Fall)

## Misc.

Beyond research, I'm passionate about staying active through badminton and hip-hop dance. I also enjoy capturing moments through [photography](https://www.instagram.com/photograbear_/).

Music-wise, I'm into Taiwanese indie and hip-hop, frequently listening to artists like [Gummy B](https://www.youtube.com/watch?v=QvrIk0Ff_DI), [草東沒有派對 (No Party For Cao Dong)](https://youtu.be/j2311FZWoFQ), and [國蛋 GorDoN](https://youtu.be/BZJLX-jDa9k).
