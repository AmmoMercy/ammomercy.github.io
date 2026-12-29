---
layout: about
title: about
permalink: /
subtitle: Ph.D. Candidate at <a href='https://www.fzu.edu.cn/'>Fuzhou University</a> & CSC Joint Ph.D. / Research Intern at <a href='https://www.a-star.edu.sg/cfar'>CFAR, A*STAR</a>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Ph.D. Candidate (he/him)</p>
    <p>College of Computer and Data Science</p>
    <p>Fuzhou University, Fuzhou, China</p>
    <p>CSC Joint Ph.D. & Intern, CFAR, A*STAR, Singapore</p>
    <p>Email: chuanjian.liATqq.com</p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<script>
  (function () {
    var params = new URLSearchParams(window.location.search);
    if (params.get("lang") === "en") {
      try { localStorage.setItem("lang_pref", "en"); } catch (e) {}
      if (window.history && window.history.replaceState) {
        window.history.replaceState(null, "", window.location.pathname);
      }
      return;
    }
    var pref = null;
    try { pref = localStorage.getItem("lang_pref"); } catch (e) {}
    if (pref === "en") return;
    var lang = (navigator.language || navigator.userLanguage || "").toLowerCase();
    if (pref === "zh" || lang.indexOf("zh") === 0) {
      window.location.replace("/zh/");
    }
  })();
</script>

<p style="font-size: 0.9rem; margin-bottom: 1rem;">🌐 <strong>English</strong> | <a href="/zh/" onclick="try{localStorage.setItem('lang_pref','zh')}catch(e){}">中文</a></p>

I am **Chuanjian Li** (李传健; [FZU Feature](https://stuic.fzu.edu.cn/info/1043/5847.htm)), a Ph.D. candidate in Electronic Information at the [College of Computer and Data Science](https://ccds.fzu.edu.cn/), [Fuzhou University](https://www.fzu.edu.cn/) (Sep. 2024 – Present), supervised by [Prof. Hehong Zhang](https://ccds.fzu.edu.cn/info/1202/8847.htm). From Sep. 2026 to Sep. 2027, I am a CSC-sponsored Joint Ph.D. Candidate & Research Intern at the [Centre for Frontier AI Research (CFAR), A\*STAR](https://www.a-star.edu.sg/cfar) in Singapore, supervised by [Dr. Wei Zhao](https://www.a-star.edu.sg/cfar/about-cfar/our-team/wei-zhao). Previously, I received my M.Eng. degree in Computer Application Technology from Fuzhou University (Sep. 2021 – Jun. 2024) and my B.Eng. degree in Software Engineering from the College of Computer Science and Technology, [Huaqiao University](https://www.hqu.edu.cn/) (Sep. 2017 – Jun. 2021).

### Research Interests

My research sits at the intersection of **Control Theory** and **Artificial Intelligence**, with a particular focus on:

- **Tracking Differentiators (TD) & Discrete-Time Optimal Control (DTOC)**: higher-order unbiased tracking differentiators, discrete boundary-layer synthesis, and phase-lead compensation
- **Active Disturbance Rejection Control (ADRC) & High-Precision Disturbance Estimation**: real-time state and total disturbance observation and rejection under strong measurement noise
- **Intelligent Optimization & AI-Driven Control**: intelligent parameter tuning and frontier AI methods for complex nonlinear engineering systems
- **Aerospace & Rail Applications**: Flight Environment Simulation Systems (Altitude Test Facilities) pressure control and Maglev train levitation gap control

### Education & Experience

- **Sep. 2026 – Sep. 2027**: CSC Joint Ph.D. Candidate & Research Intern, Centre for Frontier AI Research (CFAR), A\*STAR, Singapore (Advisor: [Dr. Wei Zhao](https://www.a-star.edu.sg/cfar/about-cfar/our-team/wei-zhao))
- **Sep. 2024 – Present**: Ph.D. Candidate in Electronic Information, College of Computer and Data Science, Fuzhou University (Advisor: [Prof. Hehong Zhang](https://ccds.fzu.edu.cn/info/1202/8847.htm))
- **Sep. 2021 – Jun. 2024**: M.Eng. in Computer Application Technology, College of Computer and Data Science, Fuzhou University
- **Sep. 2017 – Jun. 2021**: B.Eng. in Software Engineering, College of Computer Science and Technology, Huaqiao University

### Honors & Awards

- **2026**: National Scholarship for Doctoral Students (Ministry of Education of China)
- **2026**: Baosteel Excellent Student Award (Baosteel Education Foundation)
- **2025**: Third Prize, 19th "Challenge Cup" National College Students' Extracurricular Academic Science and Technology Contest
- **2024**: Gold Award, China International College Students' Innovation Competition (2024)
- **2023**: Second Prize, 18th "Challenge Cup" National College Students' Extracurricular Academic Science and Technology Contest

### Publications & Links

I have published research articles in leading journals such as *Aerospace Science and Technology*, *Measurement*, *Journal of Aircraft*, *Electronics Letters*, and *Journal of Traffic and Transportation Engineering*. You can find my full publication list on the [Publications](/publications/) page, view my [CV](/cv/), or visit my [Google Scholar](https://scholar.google.com/citations?user=RjDNm88AAAAJ), [ORCID](https://orcid.org/0009-0004-2250-1006), and [ResearchGate](https://www.researchgate.net/profile/Chuanjian-Li-2).
