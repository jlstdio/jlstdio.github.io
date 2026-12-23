<style>
  .hero-wrapper {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 24px;
    width: 100%;
    margin-bottom: 24px;
  }

  .hero-main {
    flex: 1;
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 24px;
  }

  .hero-bio {
    flex: 1;
    min-width: 0;
  }

  .hero-bio p {
    margin-top: 0;
    margin-bottom: 12px;
  }

  .hero-photo {
    flex-shrink: 0;
  }

  .hero-photo img {
    width: 200px;
    border-radius: 12px;
    display: block;
  }

  .hero-affiliation {
    flex: 0 0 10%;
    min-width: 56px;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 12px;
    border-left: 1px solid #d0d7de;
    padding-left: 12px;
  }

  .hero-affiliation img {
    width: 100%;
    height: auto;
    object-fit: contain;
    display: block;
  }

  .aff-divider {
    width: 70%;
    height: 1px;
    background-color: #d0d7de;
  }

  @media (max-width: 768px) {
    .hero-wrapper {
      gap: 12px;
    }

    .hero-main {
      flex-direction: column-reverse;
      align-items: flex-start;
      gap: 16px;
    }

    .hero-photo img {
      width: 140px;
    }
  }
</style>

<div class="hero-wrapper">
  <div class="hero-main">
    <div class="hero-bio">
      <p>Focusing on deeply understanding sensor data from the physical world and leveraging that insight to make systems run as efficiently as possible.</p>
      <p>Ph.D. Student in Integrated Technology @ Yonsei Univ. Advised by <a href="https://sites.google.com/site/jeonggilko">Jeonggil Ko</a></p>
      <p>
        <a href="mailto:joonlee.jlstdio@gmail.com">
          <img alt="Gmail Badge" src="https://img.shields.io/badge/-Gmail-d14836?style=flat-square&logo=Gmail&logoColor=white" style="vertical-align: middle;" />
        </a> : joonlee.jlstdio@gmail.com
      </p>
    </div>
    <div class="hero-photo">
      <img alt="20260910_122936" src="https://github.com/user-attachments/assets/c4bfbe98-9046-419a-93ab-b1e65dceec6b" />
    </div>
  </div>

  <div class="hero-affiliation">
    <img alt="기본형_심볼-02" src="https://github.com/user-attachments/assets/0d6be330-872f-40df-97ad-121378437673" />
    <div class="aff-divider"></div>
    <img alt="hongik_emblem_navy" src="https://github.com/user-attachments/assets/5b056eb1-7576-494f-8705-0439c232ced1" />
    <img alt="Michigan-Engineering Vertical-REV-BLUE-RGB" src="https://github.com/user-attachments/assets/8538fd8c-e6d9-4864-8db0-3859b4fac5d9" />
  </div>
</div>

## ✨ research interest

<div id="auto-scroll-gallery" style="display: flex; overflow-x: auto; gap: 12px; padding-bottom: 10px;">
  <img style="height: 300px; width: auto; flex-shrink: 0; object-fit: cover;" alt="demo_shorten_small" src="https://github.com/user-attachments/assets/4ce4a451-a6eb-4d53-a71e-c639a5209d7a" />
  <img style="height: 300px; width: auto; flex-shrink: 0; object-fit: cover;" alt="20260528_180449" src="https://github.com/user-attachments/assets/2d36bf46-a55b-4d27-a958-dc15d154e950" />
  <img style="height: 300px; width: auto; flex-shrink: 0; object-fit: cover;" alt="20250910_123836" src="https://github.com/user-attachments/assets/4b1400a0-29f9-43d8-b679-f4c2b6687012" />
  <img style="height: 300px; width: auto; flex-shrink: 0; object-fit: cover;" alt="IMG_1162" src="https://github.com/user-attachments/assets/c8e1b7bb-6536-42df-bc7c-14bee2a7c946" />
  <img style="height: 300px; width: auto; flex-shrink: 0; object-fit: cover;" alt="image" src="https://github.com/user-attachments/assets/76a7656e-67eb-4ab1-bb51-092501c19cd9" />
  <img style="height: 300px; width: auto; flex-shrink: 0; object-fit: cover;" src="https://github.com/user-attachments/assets/bf089d33-d2cf-46d0-8ceb-d6119b4f0edb" />
  <img style="height: 300px; width: auto; flex-shrink: 0; object-fit: cover;" alt="20250927_164438" src="https://github.com/user-attachments/assets/b3508741-160d-44db-816c-0d0c8640c817" />
</div>

<script>
  document.addEventListener("DOMContentLoaded", () => {
    const gallery = document.getElementById("auto-scroll-gallery");
    if (!gallery) return;
    let isPaused = false;
    let isFinished = false;
    let isPointerDown = false;
    let resumeTimer = null;
    let exactScrollLeft = 0;
    const speed = 0.6;
    const pauseScroll = () => {
      if (isFinished) return;
      isPaused = true;
      clearTimeout(resumeTimer);
    };
    const scheduleResume = (delay = 400) => {
      if (isFinished || isPointerDown) return;
      clearTimeout(resumeTimer);
      resumeTimer = setTimeout(() => {
        if (isFinished || isPointerDown) return;
        exactScrollLeft = gallery.scrollLeft;
        isPaused = false;
      }, delay);
    };
    gallery.addEventListener("pointerdown", () => {
      isPointerDown = true;
      pauseScroll();
    }, { passive: true });
    window.addEventListener("pointerup", () => {
      if (!isPointerDown) return;
      isPointerDown = false;
      scheduleResume(400);
    }, { passive: true });
    window.addEventListener("pointercancel", () => {
      if (!isPointerDown) return;
      isPointerDown = false;
      scheduleResume(400);
    }, { passive: true });
    gallery.addEventListener("wheel", () => {
      pauseScroll();
      scheduleResume(400);
    }, { passive: true });
    gallery.addEventListener("touchstart", () => {
      isPointerDown = true;
      pauseScroll();
    }, { passive: true });
    gallery.addEventListener("touchend", () => {
      isPointerDown = false;
      scheduleResume(400);
    }, { passive: true });
    setTimeout(() => {
      exactScrollLeft = gallery.scrollLeft;
      const step = () => {
        if (isFinished) return;
        const maxScroll = gallery.scrollWidth - gallery.clientWidth;
        if (maxScroll > 0 && gallery.scrollLeft >= maxScroll - 1) {
          isFinished = true;
          return;
        }
        if (!isPaused) {
          exactScrollLeft += speed;
          gallery.scrollLeft = exactScrollLeft;
        }
        requestAnimationFrame(step);
      };
      requestAnimationFrame(step);
    }, 3000);
  });
</script>

`#Robotics` `#Mobile Computing`

- Systemic approach for efficient & realtime AI inference on robotics & edges devices
- Multimodal perception for richer situational awareness and robust decision-making

## 🐧 Curriculum Vitae
[CV - Sep 2026.pdf](https://github.com/user-attachments/files/36729173/CV.-.Sep.2026.pdf)

## ✍🏻 Writings
[Opinions on Various Things and Concepts (KR written, Translatable)](https://brunch.co.kr/@jlstdio)

Recent posts
- [새로운 교육의 페러다임: 사회적 실패에 대한 관용의 시스템, 그로인한 사회적 비용의 절감](https://brunch.co.kr/@jlstdio/19)
- [좋은 창의력이란: 근본적 원리를 바탕으로 반복적인 고뇌를 통한 좋은 창의력의 발현](https://brunch.co.kr/@jlstdio/17)
- [AGI를 만들기 위해선 사랑이 필요한 것이 아닐까?: 기술적 관점에서 '자아'있는 AI의 구현법과 기술의 타당성](https://brunch.co.kr/@jlstdio/14)
- [개인의 신념과 국가(개인) 발전의 상관관계에 대하여: 신념이 없는 것은 국가적 손실이며, 개인에게 있어서도 손실이다.](https://brunch.co.kr/@jlstdio/12)
- [호문쿨루스 LM: LLM보다 SLM이 되어야 한다, 그리고 이 기술에는 육체가 필요하다](https://brunch.co.kr/@jlstdio/9)

# 📚 Education
- Advanced class student in [KNU Computer Engineering Education Institute for Gifted](https://gifted.knu.ac.kr/) Dec. 2014 ~ Dec. 2015
- B.S. Computer Engineering in [Hongik Univ](https://wwwce.hongik.ac.kr/dept/index.html) Mar. 2021 ~ Feb. 2025
- Ph.D. Integrated Technology in [Yonsei Univ](https://sit.yonsei.ac.kr/sit/index.do) Mar. 2025 ~

# 🔬 Experience
- [University of Michigan, Ann Arbor](https://umich.edu/) Jun. 2026 ~ Dec. 2026
  - Visiting Scholar Jun. 2026 ~ Dec. 2026
  - Study on Multi-Sensor modality understanding
- [EISlab@Yonsei Univ](https://www.eis-lab.org/research) Feb. 2024 ~ Present
  - Ph.D. Student Mar. 2025 ~ Present
  - Undergraduate Intern Feb. 2024 ~ Feb. 2025
  - efficient LLM inference & Agentic AI
    - A Dual-Process Architecture for Real-Time VLM-Based System
  - Federated Learning
      - Efficient FL
- [HCSlab@CAU](https://sites.google.com/view/hcslab-cau/home?authuser=0) Dec. 2022 ~ Feb. 2025
  - Undergraduate Intern Dec. 2022 ~ Feb. 2025
  - SCG detection using RF & RFID radar | [RFID](https://github.com/JoonLee-K/SDR_UHF_RFID_reader)
  - Developing a 3D-Printed Smartphone-Based Heart Sound Auscultation System for Affordable and User-Friendly Home Use

- [VAST](https://github.com/ARA-developer/ARA) Jan. 2020 ~ Aug. 2023 - [website](https://araconnect.site)
  - Founder & Mobile lead
  - [ARA](https://tosssync.web.app/) Service
    - Mobile(iOS | Android) Native Development
    - Project to make service that enables data transfer without OS barrier [Organization](https://www.instagram.com/vast.dev/)

# 📄 Publications
## Under Review
- [Pre3, 2026] Joonhee Lee, Jiale Zhang, Sungmin Lee, Ruiqing Wang, Jeffrey Daniel Shulkin, Yiwen Dong, Pei Zhang, JeongGil Ko. "Anonymized submission", Nov. 2026.
- [Pre2, 2026] Joonhee Lee<sup>*</sup>, Sungmin Lee<sup>*</sup>, Hyunseung Shin, Hyunmi Kim, Pei Zhang, JeongGil Ko. "Anonymized submission", Sep. 2026.
- [Pre1, 2026] Sungmin Lee<sup>*</sup>, Kichang Lee<sup>*</sup>, Joonhee Lee, JaeYeon Park, Songkuk Kim, JeongGil Ko. "Anonymized submission", Sep. 2026.

(*: Co-first authors)

## Published
- [Journal Paper] IMWUT/Ubicomp 26 [JARVIS for HVAC: LLM-based Question-Answer Framework for Sensor-driven HVAC System Interaction](https://dl.acm.org/doi/epdf/10.1145/3810210)
  - Sungmin Lee, Joonhee Lee, Minju Kang, Seungyong Lee, Dongju Kim, Jingi Hong, Jun Shin, Pei Zhang, JeongGil Ko
- [Workshop Paper] ZABAPAD workshop @ WWW 26 [Now or Never: Continuous Surveillance AIoT System for Ephemeral Events in Intermittent Sensor Networks](https://dl.acm.org/doi/10.1145/3774905.3794709)
  - Joonhee Lee, Kichang Lee, JeongGil Ko
- [Workshop Paper] ZABAPAD workshop @ WWW 26 [Statistical Analysis of 12V Power Load Uncertainty Using Conditional Probability for SDV](https://dl.acm.org/doi/10.1145/3774905.3794703)
  - Gyeongmin Han, Sungmin Lee, JoonHee Lee, Kichang Lee, JeongGil Ko
- [Poster] UIST 25 [Enabling Ubiquitous High-Fidelity Cardiac Auscultation via Integration of Smartphone and 3D Printing Technologies](https://programs.sigchi.org/uist/2025/program/content/209334)
  - Eunhwa Lee, Joonhee Lee, Siyun Lee, Junhyub Lee, Si-Hyuck Kang, and Hyosu Kim
 
## Preprints
- [Proactive Computing: Realistic frontier about systematic automation](https://arxiv.org/abs/2608.12649)
  - Joonhee Lee
- [IROS: A Dual-Process Architecture for Real-Time VLM-Based Indoor Navigation](https://arxiv.org/abs/2601.21506)
  - Joonhee Lee, Hyunseung Shin, JeongGil Ko

# 🧑‍💼 Academic / Professional Service
- <img src="https://github.com/user-attachments/assets/f07ab23c-0dbe-446c-9f28-e5234f706c7f" height="25" style="vertical-align: middle; margin-right: 6px;" /> Peer Reviewer, TIOT @ ACM (Association for Computing Machinery) Jun. 2026 ~ Present
- <img src="https://github.com/user-attachments/assets/510c2d2f-e1e4-4cf0-92e2-fb456213e09e" height="25" style="vertical-align: middle; margin-right: 6px;" /> Reviewer, ICRA 2026 SCR Workshop @ IEEE RAS (Robotics and Automation Society) Apr. 2026
  
# 🎙️ Activities
- Member @ [Young Engineers Honor Society, National Academy of Engineering of Korea](https://www.naekyehs.org/) Sep. 2022 ~ Present
  - 2023 Associate Director in Dept of Human Resource
- Review Committee @ NAEK's Engineering Technology Book 2024 ~ 25
- [P.EYE](https://readymag.com/u1427907511/peye/) Jul. 2023 ~ Aug. 2026
  - 2025 President
  - 2024 Lead of Software Dept
    - Managing Software development & Interactive wall devlopment
  - 2023 Software developer
    - VR interaction & SW infrastructure(Check-in system / Website) development

# 🏆 Honors & Awards (5 years window)
- 2025 3nd place [6th Creative Bridge Festival]()
- 2024 2nd place [5th Creative Bridge Festival](https://swb.skku.edu/scicam/notice.do?mode=view&articleNo=54470&article.offset=0&articleLimit=10)
- 2024 Scholarship [KFOC](https://kfoc.or.kr//?c=2/10)
- 2024 1st place [KU-Cambridge Campus Sharing Economy MAKEathon](https://slp.korea.ac.kr/slp/makeathon/Who.do)
- 2021 2nd place [Sejong CCEI Make-A-Thon](https://ccei.creativekorea.or.kr/sejong/custom/notice_view.do?no=20976&rnum=1107&kind=undefined&sPtime=undefined)

# 📄 Patent
- "An automatic cleaning table device and an Automatic cleaning table system comprising the same", KR-10-2025-0004780

# Presentation / Talk
- Speaker @ GDSC Hongik 8th Dev Seminar : "All about Side Project" [watch](https://www.youtube.com/watch?v=KBEyha-x79Q)
- Speaker @ GDSC Ehwa : "Figma for SW development and cooperation"
- Project display @ [SOSCON(Samsung Open Source Conference)](https://soscon2017.ssdc.kr) 2017
  - [exhibition list](https://soscon2017.ssdc.kr/exhibition.html) | [article](http://bit.ly/336FTFc)
  - Presenting WAG project
- Speaker @ [서울혁신센터](https://m.onoffmix.com/event/108155) 제5회 기술공유회 2017
  - Introduction to opensource technology in UAV system & modeling light weight frame on various materials

# 📎 Teaching / Mentoring
- Mentor @ [서울런 멘토단](https://slearn.seoul.go.kr/front/mentoringIntro.do) (Aug. 2022 ~ Feb. 2023)
- TA @ Software Project (Undergraduate), School of Integrated Technology ,Yonsei Univ (Fall. 2025)
  
# 🧩 Side Projects
#### 0️⃣ Currently
- TBA

#### 0️⃣ Concluded
- [vibTouch](https://github.com/jlstdio/vibTouch)
- [Mogak](https://mogak.site) project
    - place recommendation service to meet user's mood, and needs using ML/DL to find image ambiance, and review comment analysis.
- [Dum-E](https://github.com/jlstdio/DUM-E) : A small AI robotics project. LLM Reasoning, performing the task by robot arm.
- [HomemadeNN](https://github.com/jlstdio/HomemadeNN) : Making Neural Net only using Numpy & Pandas.
- [SKDM](https://github.com/jlstdio/SKDM) : Mobile sensor based keyboard stroke decode model. Using only Acceleration & Audio from mobile device. Upto 93% of the accuracy was achieved.
- [LNDT-Private Repo](https://github.com/jlstdio/LocalNetworkDataTransfer) : Making P2P system that doesn't require internet access while achieving data transfer with iOS & Android & MacOS & Windows : This is part of ARA project
- [Penso](https://github.com/PensoTeam) project : Gaze tracking system project, for 'deep learning' learning purpose (Nov, 2021~)
- [RE](https://github.com/jlstdio/Re) project : Up-cycling project, making application that can make old smartphone into smart home hub & smart speaker. This project also has intent to reuse old smartphone which is very hard to be thrown away
- [mobile 한글시계-Maintaining](https://hangulclock.today/#/) projet(안드로이드 개발) : Maintaining & small updates (2018~)
- [New Sense-Finished](https://github.com/jlstdio/NewSense) : Obstacle warning item for safe bike riding (2018)
- [WAG-Stopped](https://github.com/jlstdio/WAG-Project) : Stands for Water, Air, Ground; project to make drone that can go on air, underwater, on ground for emergency situation (2014~2019)
