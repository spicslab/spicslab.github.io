---
---

# Welcome to SPICS Lab

<div id="site-notice" class="notice">
  <button class="notice-close" onclick="closeNotice()">&times;</button>
  <strong style="color:#7245BA">Notice</strong>
  <ol class="notice-list" start="0">
    <li>연구실 인턴/석사/박사 지원자는 공지 아래 본문 및 <a href="https://spicslab.github.io/contact/">contact 페이지</a> 참고</li>
    <li><strong style="color:#e74d3c">기업/연구소 인턴십 모집</strong> (구체적인 건 PI에게 문의)
      <ul class="notice-sublist">
        <li>AI 데이터센터 자산 관제 (12월 말 ~ 끝날 때까지)</li>
        <li>AI-DLP (2월~8월 예정)</li>
        <li>TEE 기반 AI 서비스 개발 (2월~8월 예정)</li>
        <li>온디바이스 LLM jailbreaking (1월~6월 예정)</li>
      </ul>
    </li>
    <li>본 연구실은 여러 대학·기업 연구실과 함께 end-to-end Secure AI-as-a-Service 구현을 위한 공동 태스크포스에 참여하고 있습니다. 주요 트랙은 <strong style="color:#7245BA">AI-DLP</strong>(LLM 서비스의 프롬프트 정제·데이터 유출 방지)와 <strong style="color:#1941D4">Secure Harness</strong>(에이전트 워크플로 가드레일) 두 가지입니다. 이 주제나 다른 연구 주제에 관심 있으면 <a href="https://spicslab.github.io/contact/">contact 페이지</a>를 읽고 PI에게 이메일 주세요.</li>
  </ol>
</div>

<style>
.notice-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.35);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.notice {
  position: relative;
  width: 100%;
  max-width: min(1000px, 95vw);
  background: white;
  border: 1px solid #ccc;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
  padding: 20px 24px 20px 24px;
  text-align: left;
}

.notice-list {
  margin: 10px 0 0 0;
  padding-left: 1.6em;
}

.notice-list li {
  margin-bottom: 8px;
  line-height: 1.5;
}

.notice-sublist {
  list-style-type: "- ";
  margin: 4px 0 0 0;
  padding-left: 1.2em;
}

.notice-sublist li {
  margin-bottom: 2px;
}

.notice-list li:last-child {
  margin-bottom: 0;
}

.notice-close {
  position: absolute;
  top: 8px;
  right: 10px;
  border: none;
  background: transparent;
  font-size: 24px;
  cursor: pointer;
}
</style>

<script>
function closeNotice() {
  document.getElementById("site-notice").style.display = "none";
}
</script>

<strong style="color:#e74d3c">The website is currently under major reconstruction.</strong>

Hi! Welcome to Secure and Private Intelligence Computing Systems (SPICS) Lab. 
Our research focuses on :

<li><strong style="color:#e74d3c"> AI Data Security &amp; Privacy </strong></li>
<li><strong style="color:#e74d3c"> AI Agent Security </strong></li>
<li><strong style="color:#e74d3c"> Next-Generation Cryptosystems </strong></li>
<li><strong style="color:#e74d3c"> AI for Security </strong></li>

In particular, we study how to protect sensitive data, securely control AI-agent workflows, and defend AI-driven systems against emerging threats such as prompt injection, RAG poisoning, and unsafe tool use.

<strong>We are looking for self-motivated and passionate students who are interested in security, privacy, cryptography, and AI.</strong> 
We have several projects collaborating with various research groups, in which you may participate after a short practice period. 
Please first read <a href="https://spicslab.github.io/contact/">this page</a>, then send the PI an email. 
We look forward to meeting you.



{% include section.html %}

## Highlight News
<li><strong>[Dec. 2026]</strong> Check out <a href="https://kiisc.or.kr/bbs/guide/article/5272">Prof Nam's introductory lecture on data privacy</a> (in Korean), published by KIISC.</li>
<li><strong>[Nov. 2026]</strong> HORT is accepted to Springer IJIS.</li>
<li><strong>[Oct. 2026]</strong> We are visiting CISC 2026-W. Meet you there.</li>
<li><strong>[Oct. 2026]</strong> Prof Nam gave a talk at a seminar at UNIST.</li>
<li><strong>[Sep. 2026]</strong> Prof Nam gave a talk at ETRI (한국전자통신연구원 수도권연구센터).</li>
<details>
  <summary>Show More</summary>
<li><strong>[Sep. 2026]</strong> Prof Nam joins the Program Committee of DATE 2027.</li>
<li><strong>[Sep. 2026]</strong> Prof Nam gave a talk at OSIA Workshop.</li>
<li><strong>[Aug. 2026]</strong> Prof Nam gave a talk at KIISE WDSC Workshop.</li>
<li><strong>[Aug. 2026]</strong> Prof Nam joins the Program Committee of Usenix Security 2027.</li>
<li><strong>[Jun. 2026]</strong> Prof Nam joins the Program Committee of ASIACCS 2027.</li>
<li><strong>[Mar. 2026]</strong> HEPIC is accepted to ASPLOS 2026. See you in Pittsburgh.</li>
  <li><strong>[Mar. 2026]</strong> SPICS Lab Website is being renovated (under heavy re construction).</li>
  <li><strong>[Mar. 2026]</strong> Joined Kyung Hee University as an Assistant Professor.</li>
</details>

<!--
## Highlights

{% capture text %}

We conduct various but yet well-weaved topics on the security and privacy aspects of AI systems. We also pursue research on the other direction -- using AI for security.

{%
  include button.html
  link="research"
  text="See our research topics"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/photo.jpg"
  link="research"
  title="Our Research"
  text=text
%}

{% capture text %}

SPICS Lab is looking for new members. Come and Join !!

{%
  include button.html
  link="team"
  text="Meet our team"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/photo.jpg"
  link="team"
  title="Our Team"
  text=text
%}

{% capture text %}

TBA

{%
  include button.html
  link="projects"
  text="Browse our projects"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/photo.jpg"
  link="projects"
  title="Our Projects"
  flip=true
  style="bare"
  text=text
%}
-->
