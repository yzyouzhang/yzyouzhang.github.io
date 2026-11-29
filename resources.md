---
title: Resources
layout: page
---

Datasets I have released or contributed to the community, media coverage of my work, and resources for students. Code for every paper is also linked from the [Publications](/research/) page.

<nav class="jump-nav"><a href="#datasets">Datasets</a><a href="#media-coverage">Media Coverage</a><a href="#resources-for-students">Resources for Students</a></nav>

## Datasets

### PartialEdit

A dataset of partially edited deepfake speech. Short segments of real utterances are changed with neural speech editing models, which makes it a benchmark for finding and localizing partial deepfakes.

Paper: *PartialEdit: Identifying Partial Deepfakes in the Era of Neural Speech Editing*, Interspeech 2025.

[Download (Zenodo)](https://doi.org/10.5281/zenodo.15519187){: .pub-link} [Demo page](/PartialEdit/){: .pub-link} [Paper](https://arxiv.org/abs/2506.02958){: .pub-link}

### CtrSVDD

A large benchmark for controlled singing voice deepfake detection, with real and deepfake singing vocals made by many synthesis methods across a large set of singers. It was the official dataset of the SVDD 2024 Challenge at IEEE SLT 2024. Some real vocals come from existing corpora and are rebuilt with the scripts in the baseline repository.

Paper: *CtrSVDD: A Benchmark Dataset and Baseline Analysis for Controlled Singing Voice Deepfake Detection*, Interspeech 2024.

[Train & dev set (Zenodo)](https://zenodo.org/records/10467648){: .pub-link} [Test set (Zenodo)](https://zenodo.org/records/12703261){: .pub-link} [Download scripts & baseline](https://github.com/SVDDChallenge/CtrSVDD2024_Baseline){: .pub-link} [Challenge website](https://svddchallenge.org/){: .pub-link} [Paper](https://arxiv.org/abs/2406.02438){: .pub-link}

### WildSVDD

WildSVDD is an extension of the [SingFake](#singfake) dataset: it adds more real and deepfake song clips collected from the web, and was used for the in-the-wild track of the SVDD 2024 Challenge. It was also used in the WildSVDD challenge at MIREX @ ISMIR 2024.

Paper: *SVDD 2024: The Inaugural Singing Voice Deepfake Detection Challenge*, IEEE SLT 2024.

[Raw data](https://c4q4.c15.e2-4.dev/svdd/WildSVDD_Data_092024.zip){: .pub-link} [Segmented data](https://c4q4.c15.e2-4.dev/svdd/WildSVDD_Data_Sep2024_Processed.zip){: .pub-link} [Keys & labels (Zenodo)](https://zenodo.org/records/10893604){: .pub-link} [Challenge page (MIREX 2024)](https://www.music-ir.org/mirex/wiki/2024:Singing_Voice_Deepfake_Detection){: .pub-link} [Paper](https://arxiv.org/abs/2408.16132){: .pub-link}

### SingFake

The first curated in-the-wild dataset for singing voice deepfake detection. It contains real and deepfake song clips from many singers in several languages, with test splits for unseen singers, languages, and communication channels.

Paper: *SingFake: Singing Voice Deepfake Detection*, ICASSP 2024.

[Description & annotations](https://github.com/yongyizang/SingFake){: .pub-link} [Webpage](https://www.singfake.org/){: .pub-link} [Paper](https://arxiv.org/abs/2309.07525){: .pub-link}

### ASVspoof 2019 LA-Sim

A channel-simulated version of the ASVspoof 2019 Logical Access dataset. The utterances are passed through simulated codecs and transmission channels to study how channel effects change the robustness of spoofing countermeasures.

Paper: *An Empirical Study on Channel Effects for Synthetic Voice Spoofing Countermeasure Systems*, Interspeech 2021.

[Download (Zenodo)](https://zenodo.org/records/5794671){: .pub-link} [Code](https://github.com/yzyouzhang/Empirical-Channel-CM){: .pub-link} [Paper](https://www.isca-speech.org/archive/interspeech_2021/zhang21ea_interspeech.html){: .pub-link}

### ASVspoof 5 (contributor)

The fifth edition of the ASVspoof database, for spoofing, deepfake, and adversarial attack detection with crowdsourced speech. I contributed to building the dataset as one of the data contributors.

Paper: *ASVspoof 5: Design, Collection, and Validation of Resources for Spoofing, Deepfake, and Adversarial Attack Detection Using Crowdsourced Speech*, Computer Speech & Language, 2025.

[Download (Zenodo)](https://doi.org/10.5281/zenodo.14498690){: .pub-link} [Paper](https://doi.org/10.1016/j.csl.2025.101825){: .pub-link}

<!-- ## Code

### Toolkits

- [WeDefense](https://github.com/zlin0/wedefense): an open-source toolkit for defending against fake audio.
- [VERSA](https://github.com/shinjiwlab/versa): a versatile evaluation toolkit for speech, audio, and music.
- [AcousticsML](https://github.com/RAMshades/AcousticsML): an open-source repository that goes with our review of machine learning in acoustics.

### Audio Deepfake Detection

- [AIR-ASVspoof](https://github.com/yzyouzhang/AIR-ASVspoof): one-class learning (OC-Softmax) for synthetic voice spoofing detection.
- [SAMO](https://github.com/sivannavis/samo): speaker attractor multi-center one-class learning for voice anti-spoofing.
- [CtrSVDD2024_Baseline](https://github.com/SVDDChallenge/CtrSVDD2024_Baseline): baseline systems for the SVDD 2024 Challenge.
- [MSOC](https://github.com/bok-bok/MSOC): multi-stream fusion with one-class learning for audio-visual deepfake detection.

### Spatial Audio / HRTF

- [HRTF Tutorial @ DAFx 2026](https://github.com/yzyouzhang/dafx2026-hrtf-tutorial): a hands-on tutorial on HRTF modeling, from neural fields to personalized spatial audio.
- [HRTF Field](https://github.com/yzyouzhang/hrtf_field): one representation for measured HRTF magnitudes across databases, built with neural fields.
- [HRTF_field_norm](https://github.com/YutongWen/HRTF_field_norm): reduces the differences between databases to learn one HRTF representation.

More code for my other projects is on my [GitHub](https://github.com/yzyouzhang).

## Talks and Tutorials
- **2026/09** From Neural Fields to Personalized Spatial Audio: A Hands-on Tutorial on HRTF Modeling, DAFx 2026. [Slides](/resources/DAFx-HRTF-Tutorial-0901.pdf){: .pub-link} [Code](https://github.com/yzyouzhang/dafx2026-hrtf-tutorial){: .pub-link}
- **2026/04** Towards Human-Centric Multimodal Generative Audio AI, Télécom Paris. [Slides](/resources/Telecom_Paris_Seminar_Slides.pdf){: .pub-link}
- **2026/02** From Neural Fields to Perception-Informed Learning: Scalable and Perceptually Grounded HRTF Personalization, C4DM @ QMUL. [Slides](/resources/HRTF_talk_Neil_c4dm.pdf){: .pub-link} [YouTube](https://youtu.be/LLKQsqUqs9k){: .pub-link}
- **2024/04** Personalizing Spatial Audio: Machine Learning for Personalized HRTF Modeling in Gaming (tutorial). [Slides](/resources/Personalizing_Spatial_Audio_Machine_Learning_for_Personalized_Head-Related_Transfer_Functions_(HRTFs)_Modeling_in_Gaming.pdf){: .pub-link}
- **2023/12** Improving Generalization Ability for Audio Deepfake Detection, Nanjing University. [Slides](/resources/Improving_Generalization_Ability_for_Audio_Deepfake_Detection_20231228_Nanjing_University.pdf){: .pub-link} -->

## Media Coverage

- [Why AI-generated audio is so hard to detect](https://www.nbcnews.com/tech/misinformation/ai-generated-audio-detect-tool-model-rcna136634), *NBC News*
- [News10NBC Investigates: Here’s what happened when we did a deep fake on Berkeley Brean’s voice](https://www.whec.com/investigations/news10nbc-investigates-heres-what-happened-when-we-did-a-deep-fake-on-berkeley-breans-voice/), *WHEC-TV Rochester*
- [Audio deepfake detective developing new sleuthing techniques](https://www.rochester.edu/newscenter/audio-deepfake-detective-developing-new-sleuthing-techniques-573482/), *University of Rochester News Center*

## Resources for Students
Shared in the hope that they help students preparing their own applications:

- [Audio Research in the US](https://github.com/yzyouzhang/Audio_Research_in_US/): a curated list of professors at U.S. universities working on speech, music, audio, and acoustics, for students looking for RA, Ph.D., or postdoc positions in audio research. Contributions are welcome!
<!-- - Academic job application statements: [Research](/resources/You_Neil_Zhang_research_statement.pdf), [Teaching](/resources/You_Neil_Zhang_teaching_statement.pdf), [Diversity](/resources/You_Neil_Zhang_diversity_statement.pdf) -->
<!-- - [Application materials for the Edward Peck Curtis Award for Excellence in Teaching](/resources/Teaching_Award_application_materials_Neil.pdf) (Jan 2024)
- [ICASSP 2023 Rising Stars in Signal Processing poster](/resources/ICASSP2023_Rising_Star_Neil_final.pdf) -->
