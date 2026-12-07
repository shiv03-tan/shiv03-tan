<!-- Header banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f4c81,100:2bb3a3&height=200&section=header&text=Shivani%20Kumari&fontSize=48&fontColor=ffffff&desc=AI%20for%20Medical%20Imaging%20%C2%B7%20PhD%20Student%20at%20YunTech%2C%20Taiwan&descSize=18&descAlignY=70" alt="Shivani Kumari banner" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3500&pause=800&color=2BB3A3&center=true&vCenter=true&width=640&lines=Teaching+AI+to+read+eye+scans;Finding+diabetic+eye+disease+earlier;Measuring+blood+glucose+without+needles" alt="Typing intro" />
</p>

<p align="center">
  <a href="https://scholar.google.com/citations?user=0HL3iw0AAAAJ&hl=en"><img src="https://img.shields.io/badge/Google%20Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white" alt="Google Scholar" /></a>
  <a href="https://orcid.org/0009-0000-2609-7005"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white" alt="ORCID" /></a>
  <a href="https://linkedin.com/in/shivani-kumari-0ab2931b0"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:shivanikumaribit1998@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

## 👋 About me

I'm a PhD student in **Data Science and AI Applications** at National Yunlin University of Science and Technology (YunTech), Taiwan.

**In one sentence:** I build AI that looks at photos of the back of the eye and helps doctors find diabetes-related eye disease early, before it damages vision.

I also work on AI for **checking blood sugar without a finger-prick**, using light and sound instead of needles.

---

## 🩺 Why this matters

Diabetes can slowly damage the small blood vessels in the eye. This is called **diabetic retinopathy**, and it is a leading cause of preventable blindness. Catching it early means treatment can save sight, but there are not enough eye specialists to screen everyone. AI can help by flagging which patients need attention first.

```mermaid
flowchart LR
    A["📷 Eye image<br/>(fundus, ultra-widefield, OCT)"] --> B["🧠 AI model"]
    B --> C["🔍 Which lesions are present?<br/>(7 lesion types)"]
    B --> D["📊 How severe is the disease?<br/>(5 grades)"]
    C --> E["✅ Do the lesions and the grade agree?"]
    D --> E
    E --> F["👩‍⚕️ Easier for doctors to trust and check"]
```

---

## 🔬 What I'm working on now

> 🚧 **These projects are ongoing and not yet published.** Code and results will be shared after publication.

| | Project | In plain words |
|:-:|---|---|
| 📊 | **Diabetic retinopathy grading** | Teaching AI to rate disease severity on a 5-level scale, using medical grading rules that doctors already follow. |
| 🔍 | **Retinal lesion recognition** | Teaching AI to spot 7 kinds of damage in the eye, including rare ones that are easy to miss. Built on RETFound, a foundation model for eye images. |
| 🔗 | **Grade–lesion consistency** | Making sure the AI's severity grade matches the damage it actually finds, so its answers make clinical sense. |
| 🌐 | **Ultra-widefield imaging** | Working with wide-angle eye photos that show much more of the retina than standard photos. |
| 🧩 | **Anatomy-aware grading** | Studying how knowledge of eye anatomy and lesions helps grading models. |
| 💧 | **OCT and macular edema** *(early stage)* | Grading swelling in the center of the retina from 3D OCT scans. |
| 📚 | **Review paper** | Surveying AI models that grade diabetic retinopathy and also show which lesions they found. |
| 🩸 | **Needle-free glucose prediction** | Predicting blood sugar from optical sensor data with tabular foundation models (TabPFN). |

Most of the eye work uses the public **MMRDR** dataset, which has color fundus and ultra-widefield images.

---

## 🏆 Highlights

- 🎉 **Accepted at JCMIT 2026 (poster):** *Do Dedicated Lesion Heads Improve Rare-Lesion Recognition in Ultra-Widefield Diabetic Retinopathy Images? A Capacity-Matched Head Ablation (Single-Seed Pilot)*
- 🥈 **Best Paper Runner-Up**, IEEE SmartIoT 2024
- 🎓 **Outstanding Student Scholarship** (PhD)
- 🥇 **1st Prize**, VinBigData Chest X-ray Detection Competition

---

## 📄 Selected publications

| Year | Paper | Venue |
|:-:|---|---|
| 2025 | Simulation-Driven Design of a Non-Invasive Photoacoustic Glucose Monitoring Device With IoT Integration and Hybrid Energy Harvesting · [DOI](https://doi.org/10.1109/MIOT.2025.3639278) | IEEE Internet of Things Magazine |
| 2026 | Multi-scale Vessel and Lesion Feature Fusion for Early Diabetic Retinopathy Detection using Fundus Images · [DOI](https://doi.org/10.1117/12.3109894) | Proc. SPIE (IWAIT 2026) |
| 2026 | Non-Invasive Glucose Monitoring Using Ultrasound and AI: A Comprehensive Review · [DOI](https://doi.org/10.29424/JIT.202603_8(1).0003) | Journal of Innovative Technology |
| 2024 | UAV-Based Deep Learning with Tiny-YOLOv9 for Paddy Rice Disease Detection · [DOI](https://doi.org/10.1109/SmartIoT62235.2024.00012) | IEEE SmartIoT 2024 🥈 |

Full list on [Google Scholar](https://scholar.google.com/citations?user=0HL3iw0AAAAJ&hl=en).

---

## 🛠️ Tools I use

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/MATLAB-0076A8?style=flat-square&logo=mathworks&logoColor=white" alt="MATLAB" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white" alt="LaTeX" />
</p>

**Imaging:** color fundus · ultra-widefield · OCT · OCTA · ultrasound · photoacoustic · MRI · CT

---

## 🤝 Open to

Research internships and collaborations in **medical image analysis** and **AI for healthcare**. Feel free to reach out by [email](mailto:shivanikumaribit1998@gmail.com).

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2bb3a3,100:0f4c81&height=100&section=footer" alt="footer" />
</p>
