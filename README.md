<!-- ============ RESPONSIVE LIGHT / DARK BANNER ============ -->
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=220&section=header&text=%20&fontSize=60&animation=fadeIn">
    <source media="(prefers-color-scheme: light)" srcset="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,2,12&height=220&section=header&text=%20&fontSize=60&animation=fadeIn">
    <img alt="Banner" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,2,12&height=220&section=header&text=%20&fontSize=60&animation=fadeIn" width="100%">
  </picture>
</div>

<!-- ============ TITLE ============ -->
<h1 align="center">Hey there, I'm Shanmugalakshmi 👋</h1>

<!-- ============ ANIMATED TYPING TEXT ============ -->
<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=FF69B4&center=true&vCenter=true&width=640&height=50&lines=Aspiring+Full+Stack+Developer;Java+%7C+Spring+Boot+%7C+SQL;Solving+problems+one+line+at+a+time" alt="Typing SVG" />
  </a>
</p>

<!-- ============ BADGES ============ -->
<p align="center">
  <a href="https://github.com/San15082005?tab=followers">
    <img src="https://img.shields.io/github/followers/San15082005?style=for-the-badge&logo=github&logoColor=white&label=Followers&labelColor=F8BBD0&color=FF69B4" alt="GitHub followers" />
  </a>
  <a href="https://github.com/San15082005/San-portfolio/stargazers">
    <img src="https://img.shields.io/github/stars/San15082005/San-portfolio?style=for-the-badge&logo=github&logoColor=white&label=Stars&labelColor=F8BBD0&color=FF69B4" alt="GitHub stars" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=San15082005&style=for-the-badge&label=Profile+Views&labelColor=F8BBD0&color=FF69B4" alt="Profile views" />
</p>

<br>

<!-- ============ ABOUT ME (65% TEXT / 35% IMAGE) ============ -->
<h2 align="center">✨ About Me</h2>

<table align="center" width="100%" border="0" cellspacing="0" cellpadding="10">
  <tr>
    <td width="65%" valign="middle">
      <p>👩‍💻 I'm <b>Shanmugalakshmi I</b>, a final-year <b>Computer Science Engineering</b> student at <b>Government College of Engineering, Tirunelveli</b> (CSE '27), based in <b>Palayankottai, Tamil Nadu</b>.</p>
      <p>🔭 Currently building <b>my portfolio and full-stack projects</b></p>
      <p>🌱 Currently learning <b>Spring Boot, REST APIs and SQL</b></p>
      <p>🤝 Open to <b>internships and entry-level Full Stack / Java Developer roles</b></p>
      <p>💬 Ask me about <b>Java, DSA, HTML/CSS/Bootstrap</b></p>
      <p>⚡ Fun fact: I'm a <b>Shooting Stars Foundation Fellow</b>, helping run leadership, scholarship and STEM programs</p>
    </td>
    <td width="35%" align="center" valign="middle">
      <img src="https://github.com/San15082005.png" alt="Shanmugalakshmi" width="100%" style="border-radius: 16px;" />
    </td>
  </tr>
</table>

<br>

<!-- ============ TECH STACK ============ -->
<h2 align="center">🛠️ Tech Stack</h2>

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=java,spring,mysql,html,css,bootstrap,git,github,vscode&perline=9" alt="My Skills" />
  </a>
</p>

<br>

<!-- ============ GITHUB STATS ============ -->
<h2 align="center">📊 GitHub Stats</h2>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=San15082005&theme=default&hide_border=true&background=00000000&ring=EF93C4&fire=FF69B4&currStreakNum=FF69B4&currStreakLabel=EF93C4&sideNums=F8BBD0&sideLabels=EF93C4&dates=F8BBD0&stroke=F8BBD0" alt="GitHub Streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=San15082005&bg_color=00000000&color=EF93C4&line=FF69B4&point=F8BBD0&area=true&area_color=F8BBD0&title_color=FF69B4&hide_border=true&radius=10" alt="Contribution Graph" width="95%" />
</p>

<br>

<!-- ============ CONTRIBUTION SNAKE ============ -->
<h2 align="center">🐍 Contribution Snake</h2>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/San15082005/San15082005/output/github-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/San15082005/San15082005/output/github-snake.svg">
    <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/San15082005/San15082005/output/github-snake.svg" width="95%">
  </picture>
</p>

<!-- ------------------------------------------------------------
     GITHUB ACTION FOR THE SNAKE
     Create the file: .github/workflows/snake.yml
     Paste the workflow below (without the comment markers).
     Then: Settings > Actions > General > Workflow permissions
     > "Read and write permissions". Run it once from the Actions tab.

     name: Generate Snake Animation

     on:
       schedule:
         - cron: "0 0 * * *"
       workflow_dispatch:
       push:
         branches:
           - main

     permissions:
       contents: write

     jobs:
       generate:
         runs-on: ubuntu-latest
         timeout-minutes: 10
         steps:
           - name: Generate snake SVGs
             uses: Platane/snk/svg-only@v3
             with:
               github_user_name: ${{ github.repository_owner }}
               outputs: |
                 dist/github-snake.svg?palette=github-light&color_snake=FF69B4&color_dots=F8BBD0,EF93C4,FF69B4,FF1493,C71585
                 dist/github-snake-dark.svg?palette=github-dark&color_snake=FF69B4&color_dots=3b1f2b,8e4a6b,EF93C4,FF69B4,FFC0E3

           - name: Push to the output branch
             uses: crazy-max/ghaction-github-pages@v3.1.0
             with:
               target_branch: output
               build_dir: dist
             env:
               GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
     ------------------------------------------------------------ -->

<br>

<!-- ============ CONNECT ============ -->
<h2 align="center">🌸 Let's Connect</h2>

<p align="center">
  <a href="https://www.linkedin.com/in/shanmugalakshmi-i-3634b4292">
    <img src="https://img.shields.io/badge/LinkedIn-FF69B4?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:bsandhya1508@gmail.com">
    <img src="https://img.shields.io/badge/Email-FF69B4?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/San15082005/San-portfolio">
    <img src="https://img.shields.io/badge/Portfolio-FF69B4?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio" />
  </a>
</p>

<p align="center">
  <i>💖 Thanks for stopping by! Drop a ⭐ if you liked what you saw. 💖</i>
</p>

<!-- ============ PINK CAPSULE RENDER WAVING FOOTER ============ -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,2,12&height=140&section=footer&reversal=true" width="100%" alt="Footer" />
</div>
