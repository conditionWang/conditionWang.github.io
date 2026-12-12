---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

This is Lixu Wang. I am an assistant professor in the School of AI at [The Chinese University of Hong Kong (Shenzhen)](https://www.cuhk.edu.cn/en), where I direct [Lixu's Lab](/lab/). Previously, I was a research fellow at Nanyang Technological University (NTU) and worked with [Prof. Wei Dong](https://weidong.hk/). I received my Ph.D. in Computer Science at Northwestern University (NU), advised by [Prof. Xiao Wang](https://wangxiao1254.github.io/) and [Prof. Qi Zhu](https://scholar.google.com/citations?user=TN09YMcAAAAJ&hl=en), and supported by [IBM PhD Fellowship](https://researchweb.draco.res.ibm.com/university/awards/fellowships-awardees.html). Before Northwestern, I obtained my B.E. from Zhejiang University (ZJU) in July 2020 under the supervision of [Prof. Xiaoyu Ji](https://sites.google.com/site/xiaoyuijh) and [Prof. Wenyuan Xu](https://scholar.google.com/citations?hl=en&user=FCsdj0YAAAAJ&view_op=list_works). I am open to all kinds of collaboration. Please email me at wanglixu@cuhk.edu.cn if you are interested in my research.

> <font color="blue">I am always looking for self-motivated students. Please email me at wanglixu@cuhk.edu.cn if you want to work with me as a PhD/MPhil/RA student. </font>


My research is dedicated to building responsible AI by addressing real-world data concerns. By enabling AI to learn effectively from broader datasets at lower cost, we empower the creation of useful models capable of transforming multiple domains. At the same time, policymakers worldwide are raising the bar for data governance. AI systems built with these data concerns addressed can support lawful data use, protect data owners’ rights, and maintain compliance across their full lifecycle. To this end, I develop novel methods in domain generalization, federated learning, continual learning, machine unlearning, and multi-party computation, drawing on optimization theory, information theory, and cryptography.



# 🔥 News
- *2026.11*: &nbsp; 🎉Our paper about efficient generative object grounding has been accepted by **AAAI 2027**.
- *2026.10*: &nbsp; 🎉Our paper about public health data has been accepted by **Nature Scientific Data**.
- *2026.09*: &nbsp; 🎉Our papers about privacy-preserving data valuation and retrieval have been accepted by **ICDE 2027** and **VLDB 2027**.
- *2026.06*: &nbsp; 🎉Our paper about harmful fine-tuning defense has been accepted by **CCS 2026**.
- *2026.03*: &nbsp; 🎉Our paper about audio privacy leakage has been accepted by **IEEE SP 2026**.
- *2026.02*: &nbsp; 🎉Our papers about heterogeneous and dynamic FL have been accepted by **CVPR 2026** and **TMLR 2026**.
- *2026.01*: &nbsp; 🎉Our paper about dynamic FL has been accepted by **TPAMI 2026**.
- *2025.09*: &nbsp; 🎉Our papers about shuffle-DP and web agent governance have been accepted by **SIGMOD 2026** and **IEEE SP 2026**.
- *2025.07*: &nbsp; 🎉Our proposal about privacy-preserving data transactions has been successfully funded (210,000 $SGD).
- *2025.06*: &nbsp; 🎉Our papers about dynamic FL, FL prompt tuning, and visual privacy leakage have been accepted by **ICCV 2025** and **MM 2025**.
- *2025.02*: &nbsp; 🎉Our paper about private downstream task adaptation of pre-trained transformers has been accepted to **CVPR 2025**.
- *2025.01*: &nbsp; 🎉Our papers about LLM unlearning and backdoor attacks have been accepted by **ICLR 2025**.
- *2024.09*: &nbsp; 🎉Our paper about Image Retrieval has been accepted by **NeurIPS 2024**.
- *2024.03*: &nbsp; Helped submit one NSF proposal with CISPA.
- *2023.12*: &nbsp; 🎉Our paper about anomaly detection has been accepted by **ICASSP 2024**.
- *2023.09*: &nbsp; 🎉Our paper about data IP has been accepted by **NeurIPS 2023**.
- *2023.08*: &nbsp; 🎉Super excited to be an **IBM PhD Fellowship** recipient.
- *2023.07*: &nbsp; 🎉Our paper about backdoor detection has been accepted by **ICCV 2023**.
- *2023.04*: &nbsp; 🎉Help submit two **NSF proposals** accepted later.
- *2023.01*: &nbsp; 🎉Our paper about domain generalization has been accepted by **ICLR 2023**.
- *2022.11*: &nbsp; Become a visiting research scientist at General Motors.
- *2022.03*: &nbsp; 🎉Our paper about incremental learning is accepted by **CVPR 2022**.
- *2022.02*: &nbsp; 🎉Our paper about incremental learning is accepted by **TNNLS 2021**.
- *2022.01*: &nbsp; 🎉Our paper about model IP is accepted by **ICLR 2022** as an **oral** presentation.
- *2021.07*: &nbsp; 🎉Our paper about domain adaptation is accepted by **ICCV 2021**.
- *2021.03*: &nbsp; 🎉Our paper about digital watermarks is accepted by **USENIX Security 2021**.
- *2020.12*: &nbsp; 🎉Our paper about federated learning is accepted by **AAAI 2021**.
- *2020.07*: &nbsp; 🎉Received **Outstanding Undergraduate Dissertation** Award of ZJU.


# 📝 Publications 
\* denotes equal contribution, \** denotes alphabetical ordering, # denotes corresponding author


## Preprint

- [**On Unlearning for Time-series Forecasting**](https://arxiv.org/abs/2610.02865)
  - Zeyu Shi\*, Yanhui Luo\*, Ziming Hong, Chongyang Gao, Kezhen Chen, Shanshan Ye, **Lixu Wang**#
  - Preprint
- [**PAC-CF: Calibrating Irreversible Frontier Pruning in LLM-Guided Search**](https://arxiv.org/abs/2604.14345)
  - Tianhao Qian, Jiayu Chen#, Zhenyu Sun, **Lixu Wang**#
  - Preprint
- [**Positive-Unlabeled Learning for Agent Safety False Alarm Auditing**](https://arxiv.org/abs/2610.02925)
  - Xichen Yan, Chongyang Gao, Kezhen Chen, Guangyi Zhang, Jiaqi Wu, **Lixu Wang**#
  - Preprint
- [**Understanding Trajectory Heterogeneity in Federated World Model Learning**](https://arxiv.org/abs/2610.02957)
  - Yipan Wei, Zhaokun Yan, Ziming Hong, Jiaqi Wu, **Lixu Wang**#
  - Preprint
- [**Storage Is Not Strategy: State-Conditioned Support Control for LLM Unlearning**](https://arxiv.org/abs/2609.37858)
  - Tianhao Qian, Ziming Hong, Chongyang Gao, Kezhen Chen, **Lixu Wang**#
  - Preprint
- [**Semantic Projection for Continual Self-Evolution of Language Agents**](https://arxiv.org/abs/2609.36626)
  - Ziyu Liu, Jun Chen, **Lixu Wang**#
  - Preprint
- [**Suppressing Pressure, Amplifying Evidence: Self-Guided Attention Steering to Mitigate Sycophancy and Stubbornness**](https://arxiv.org/abs/2610.04329)
  - Yinghao He, Mengyu Xu, Haixiang Sun, Donghan Li, Yibo Wang, **Lixu Wang**, Kezhen Chen, Chi Li, Chunwei Liu, Bharat Bhargava, Chongyang Gao
  - Preprint


## Year 2027
- **SecDVA: A Maliciously Secure Multi-Party Framework for Data Value Assessment in Modern Machine Learning Data Markets**
  - **Lixu Wang**\*, Xinpeng Yang\*, Meng Hao, Guangyi Zhang, Tianwei Zhang, Wei Dong, Chenkai Weng
  - IEEE Conference on Data Engineering, **ICDE**
- **HNSecW: A Logarithmic-Time MPC Protocol for Approximate Nearest Neighbor Search**
  - Fahong Zhang, Weijie Jin, **Lixu Wang**, Ning Luo, Xiao Wang, Wei Dong
  - International Conference on Very Large Data Bases, **VLDB**
- **CER: Generative Referring Expression Grounding as Compositional Evidence-Guided Ranking**
  - Jiaqi Wu, JIANHUA LIU, Kangqing Shen, **Lixu Wang**#, Chengxi Hu, Liming Wu, Jing Liu#
  - The Forty-First AAAI Conference on Artificial Intelligence, **AAAI**
- **A bilingual dataset for multi-scenario public health applications via counterfactual, dialogic, and adaptive modes**
  - Zhaokun Yan, Shan Xu, Gauden Galea, Fei Wu, Tianqi Chen, **Lixu Wang**, Zhaohan Liu, Zihan Hu, Linyuan Zhang, Yihan Wei, Chengxiao Dai, Lijie Feng, Zhuoqun Fu, Hongjie Yi, Boning Liu, Fan Wu
  - **Nature Scientific Data**


## Year 2026
- [**The Person Behind the Sound: Demystifying Audio Private Attribute Profiling via Multimodal Large Language Models**](https://arxiv.org/abs/2507.10016)
  - **Lixu Wang**, Kaixiang Yao, Xinfeng Li, Dong Yang, Haoyang Li, Xiaofeng Wang, Wei Dong
  - IEEE Symposium on Security and Privacy, **IEEE SP**
- [**Incorporating New Knowledge into Federated Learning: Advances, Insights, and Future Directions**](https://openreview.net/forum?id=BWBfK3B3b7)
  - **Lixu Wang**, Sun Yinggang, Yang Zhao, Jiaqi Wu, Jiahua Dong, Ating Yin, Qinbin Li, Qingqing Ye, Dusit Niyato, Tianwei Zhang, Kwok-Yan Lam, Yu Haining, Haibo Hu, Wei Dong
  - Transactions on Machine Learning Research, **TMLR**
- [**Token Buncher: Shielding LLMs from Harmful Reinforcement Learning Fine-Tuning**](https://arxiv.org/abs/2508.20697)
  - Weitao Feng*, **Lixu Wang**\*, Tianyi Wei, Jie Zhang, Chongyang Gao, Sinong Zhan, Peizhuo Lyu, Wei Dong
  - ACM Conference on Computer and Communications Security, **CCS**
- [**FedRE: A Representation Entanglement Framework for Model-Heterogeneous Federated Learning**](https://arxiv.org/abs/2511.22265)
  - Yuan Yao, **Lixu Wang**, Jiaqi Wu, Jin Song, Simin Chen, Zehua Wang, Zijian Tian, Wei Chen, Huixia Li, Xiaoxiao Li
  - IEEE/CVF Conference on Computer Vision and Pattern Recognition, **CVPR**
- [**WebCloak: Characterizing and Mitigating Threats from LLM-Driven Web Agents as Intelligent Scrapers**](https://letterligo.netlify.app/paper/SP26_WebAgent.pdf)
  - Xinfeng Li, Tianze Qiu, Yingbin Jin, **Lixu Wang**, Hanqing Guo, Xiaojun Jia, Xiaofeng Wang, Wei Dong
  - IEEE Symposium on Security and Privacy, **IEEE SP**
- [**Defense against Poisoning Attacks under Shuffle-DP**](https://arxiv.org/abs/2605.00625)
  - Siyi Wang, Qiyao Luo, Yihua Hu, **Lixu Wang**, Quanqing Xu, Chuanhui Yang, Zhan Qin, Kui Ren, Wei Dong
  - International Conference on Management of Data, **SIGMOD**
- [**Efficient Banzhaf-Based Data Valuation for k-Nearest Neighbors**](https://arxiv.org/abs/2605.21033)
  - Guangyi Zhang, Lutz Oettershagen, **Lixu Wang**, Aristides Gionis
  - International Conference on Very Large Data Bases, **VLDB**
- [**Learning From Each Other: Generalized Federated Incremental Semantic Segmentation**](https://ieeexplore.ieee.org/document/11393904/)
  - Jiahua Dong, Wenqi Liang, Yang Cong, Gan Sun, **Lixu Wang**, Henghui Ding, Yulun Zhang, Luc Van Gool
  - IEEE Transactions on Pattern Analysis and Machine Intelligence, **TPAMI**
- [**A Survey on Cloud-Edge-Terminal Collaborative Intelligence in AIoT Networks**](https://arxiv.org/abs/2508.18803)
  - Jiaqi Wu, Jing Liu, Yang Liu, **Lixu Wang**, Zehua Wang, Wei Chen, Zijian Tian, Richard Yu, Victor Leung
  - IEEE Communications Surveys and Tutorials, **COMST**


## Year 2025
- [**Phase-driven Generalization for Nonstationary Time Series**](https://arxiv.org/abs/2402.05960)
  - Payal Mohapatra\*, **Lixu Wang**\*, Qi Zhu
  - Transaction on Machine Learning Research, **TMLR** (Spotlight at NeurIPS 2025 Workshop on Learning from Time Series for Health)
- [**Federated Continuous Category Discovery and Learning**](https://openaccess.thecvf.com/content/ICCV2025/papers/Wang_Federated_Continuous_Category_Discovery_and_Learning_ICCV_2025_paper.pdf)
  - **Lixu Wang**\*, Chenxi Liu\*, Junfeng Guo, Qingqing Ye, Heng Huang, Haibo Hu, Wei Dong
  - IEEE/CVF Conference on Computer Vision, **ICCV**
- [_**Split Adaptation for Pre-trained Vision Transformers**_](https://arxiv.org/abs/2503.00441)
  - **Lixu Wang**\*, Bingqi Shang\*, Yi Li, Payal Mohapatra, Wei Dong, Xiao Wang, Qi Zhu
  - IEEE/CVF Conference on Computer Vision and Pattern Recognition, **CVPR**
- [_**On Large Language Model Continual Unlearning**_](https://arxiv.org/abs/2407.10223)
  - Chongyang Gao\** #, **Lixu Wang**\** #, Kaize Ding, Chenkai Weng, Xiao Wang, Qi Zhu
  - International Conference on Learning Representation, **ICLR**
- [**Shallow Flow Matching for Coarse-to-Fine Text-to-Speech Synthesis**](https://arxiv.org/abs/2505.12226)
  - Dong Yang, Yiyi Cai, Yuki Saito, **Lixu Wang**, Hiroshi Saruwatari
  - 39th Conference on Neural Information Processing Systems, **NeurIPS**
- [**FDPT: Federated Discrete Prompt Tuning for Black-Box Visual-Language Models**](https://arxiv.org/abs/2411.00985)
  - Jiaqi Wu, Simin Chen, Jing Tang, Yuzhe YANG, Yiming Chen, **Lixu Wang**, Song Lin, Zehua Wang, Wei Chen, Zijian Tian
  - IEEE/CVF Conference on Computer Vision, **ICCV**
- [**Can We Trust Embodied Agents? Exploring Backdoor Attacks against Embodied LLM-Based Decision-Making Systems**](https://arxiv.org/abs/2405.20774)
  - Ruochen Jiao, Shaoyuan Xie, Justin Yue, Takami Sato, **Lixu Wang**, Yixuan Wang, Qi Alfred Chen, Qi Zhu
  - International Conference on Learning Representation, **ICLR**
- [**The Eye of Sherlock Holmes: Uncovering User Private Attribute Profiling via Vision-Language Model Agentic Framework**](https://arxiv.org/abs/2505.19139)
  - Feiran Liu, Yuzhe Zhang, Xinyi Huang, Yinan Peng, Xinfeng Li, **Lixu Wang**, Yutong Shen, Ranjie Duan, Simeng Qin, Xiaojun Jia, Qingsong Wen, Wei Dong
  - ACM International Conference on Multimedia, **MM**
- [**Efficient Detection Framework Adaptation for Edge Computing: A Plug-and-play Neural Network Toolbox Enabling Edge Deployment**](https://arxiv.org/abs/2412.18230)
  - Jiaqi Wu, Shihao Zhang, Simin Chen, **Lixu Wang**, Zehua Wang, Wei Chen, Fangyuan He, Zijian Tian, F Richard Yu, Victor Leung
  - IEEE Transactions on Mobile Computing, **TMC**



## Year 2024
- [_**Semantic Feature Learning for Universal Unsupervised Cross-Domain Retrieval**_](https://arxiv.org/abs/2403.05690)
  - **Lixu Wang**, Xinyu Du, Qi Zhu
  - 38th Conference on Neural Information Processing Systems, **NeurIPS**
- [_**DACR: Distribution-Augmented Contrastive Reconstruction for Time-Series Anomaly Detection**_](https://ieeexplore.ieee.org/abstract/document/10447891/)
  - **Lixu Wang**, Shichao Xu, Xinyu Du, Qi Zhu
  - International Conference on Acoustics, Speech, and Signal Processing, **ICASSP**
- [_**A Survey of Federated Unlearning: A Taxonomy, Challenges, and Future Directions**_](https://arxiv.org/abs/2310.19218)
  - Jiaxi Yang, Yang Zhao, Yiling Tao, **Lixu Wang**, Xiaoxiao Li, Dusit Niyato
  - IEEE **Network Magazine**


## Year 2023
- [_**Deja Vu: Continual Model Generalization for Unseen Domains**_](https://openreview.net/forum?id=L8iZdgeKmI6)
  - Chenxi Liu\*\*, **Lixu Wang**\*\* #, Lingjuan Lyu#, Chen Sun, Xiao Wang, Qi Zhu
  - International Conference on Learning Representation, **ICLR**
- [_**PolicyCleanse: Backdoor Detection and Mitigation for Competitive Reinforcement Learning**_](https://openaccess.thecvf.com/content/ICCV2023/html/Guo_PolicyCleanse_Backdoor_Detection_and_Mitigation_for_Competitive_Reinforcement_Learning_ICCV_2023_paper.html)
  - Junfeng Guo, Ang Li, **Lixu Wang**, Cong Liu
  - IEEE/CVF Conference on Computer Vision, **ICCV**
- [_**Domain Watermark: Effective and Harmless Dataset Copyright Protection is Closed at Hand**_](https://proceedings.neurips.cc/paper_files/paper/2023/hash/aa6287ca31ae1474ea802342d0c8ba63-Abstract-Conference.html)
  - Junfeng Guo, Yiming Li, **Lixu Wang**, Shu-Tao Xia, Heng Huang, Cong Liu, Bo Li
  - 37th Conference on Neural Information Processing Systems, **NeurIPS**
 
## Year 2022
- [_**Federated Class-Incremental Learning**_](https://openaccess.thecvf.com/content/CVPR2022/html/Dong_Federated_Class-Incremental_Learning_CVPR_2022_paper.html)
  - Jiahua Dong\*\*, **Lixu Wang**\*\*, Zhen Fang, Gan Sun, Shichao Xu, Xiao Wang, Qi Zhu
  - IEEE/CVF Conference on Computer Vision and Pattern Recognition, **CVPR**
- [_**Non-Transferable Learning: A New Approach for Model Ownership Verification and Applicability Authorization**_](https://openreview.net/forum?id=tYRrOdSnVUy)
  - **Lixu Wang**\*, Shichao Xu\*, Ruiqi Xu, Xiao Wang, Qi Zhu
  - International Conference on Learning Representation, **ICLR** <span style="color: red;">**Oral (top 1.5%)**</span>
- [_**InOR-Net: Incremental 3D Object Recognition Network for Point Cloud Representation**_](https://ieeexplore.ieee.org/abstract/document/10054469)
  - Jiahua Dong, Yang Cong, Gan Sun, **Lixu Wang**, Lingjuan Lyu, Jun Li, Konukoglu Ender
  - IEEE Transactions on Neural Networks and Learning Systems, **TNNLS**

## Year 2021 and before
- [_**Weak Adaptation Learning: Addressing Cross-domain Data Insufficiency with Weak Annotator**_](https://openaccess.thecvf.com/content/ICCV2021/html/Xu_Weak_Adaptation_Learning_Addressing_Cross-Domain_Data_Insufficiency_With_Weak_Annotator_ICCV_2021_paper.html)
  - Shichao Xu\*, **Lixu Wang**\*, Yixuan Wang, Qi Zhu
  - IEEE/CVF Conference on Computer Vision, **ICCV**
- [_**Addressing Class Imbalance in Federated Learning**_](https://ojs.aaai.org/index.php/AAAI/article/view/17219)
  - **Lixu Wang**, Shichao Xu, Xiao Wang, Qi Zhu
  - AAAI Conference on Artificial Intelligence, **AAAI**
- [_**mID: Tracing Screen Photos via Moire Patterns**_](https://www.usenix.org/conference/usenixsecurity21/presentation/cheng-yushi)
  - Yushi Cheng, Xiaoyu Ji, **Lixu Wang**\*, Qi Pang\*, Yi-Chao Chen, Wenyuan Xu
  - USENIX Security Symposium, **Usenix Security**


# 🎖 Honors and Awards
- *2023 - 2024*: [IBM Ph.D. Fellowship](https://research.ibm.com/university/awards/fellowships-awardees.html)
- *2020*: Outstanding Undergraduate Dissertation Award (ZJU)
- *2020*: Computer Science Ph.D. Fellowship (NU)
- *2020*: Outstanding Graduate of Zhejiang (Zhejiang Provincial Government)
- *2019*: _Wang Guosong_ Outstanding Scholarship (ZJU's highest honor in EECS)
- *2018*: _1st Prize_, Chinese Mathematical Contest in Modeling, top 0.3%

# 💬 Invited Talks
- *2022.07*, Contrastive Learning for Time-Series Anomaly Detection, General Motors invited talk. 
- *2022.06*, Machine Learning with Constraints from Generalization, ZJU invited talk, Hangzhou.
- *2022.05*, Non-Transferable Learning for Model IP Protection, Sony AI Journal Club.
- *2022.03*, Federated Class-Incremental Learning, SSFAI Academic Invited Talks.

# 💻 Services
- *Reviewer/Program Committee*: CCS, NeurIPS, ICLR, ICML, CVPR, ICCV, ECCV, AAAI, MM, WACV, TNNLS, TCSVT, etc.
- *Advising*: Ruiqi Xu (B.S. NU &rarr; Ph.D. Uchicago); Chenxi Liu (M.S. NU &rarr; Ph.D. UMaryland), Jinjin Cai (M.S. NU &rarr; Ph.D. Purdue), Yufei Wang (M.S. NU &rarr; Ph.D. Northeastern), Shiyuan Duan (M.S. NU &rarr; Ph.D. UIUC), Bingqi Shang (M.S. NU &rarr; Ph.D. MSU).
