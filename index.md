---
title: 식단계획 - 체중감량비용감량
---

<p align="center"><img src="assets/icon.png" width="96" alt="식단계획 아이콘"></p>

# 식단계획 - 체중감량비용감량

**굶지 않고, 영양과 식비까지 맞추는 한 주 식단 계획**

## 지금 베타 테스트 중입니다

<p align="center">
<a href="https://github.com/yspp-alt/dietplan-app/releases/latest/download/dietplan.apk"><img src="assets/btn-android.svg" width="232" alt="Android 베타 APK 내려받기"></a>
<a href="https://testflight.apple.com/join/eUMAstjm"><img src="assets/btn-iphone.svg" width="232" alt="iPhone 베타 TestFlight 참여"></a>
</p>

<p align="center" id="visitors" style="color:#6B6475;font-size:0.9em"></p>

<!-- 방문 통계 (GoatCounter, 쿠키 없음): 브라우저마다 처음 한 번만 센다. 스크립트는 외부 서버 대신 저장소 사본(2026-12-17, ISC 라이선스)을 쓴다 -->
<script>window.goatcounter = {no_onload: true};</script>
<script data-goatcounter="https://dietplan.goatcounter.com/count" async src="assets/goatcounter-count.js" onload="dpCount()"></script>
<script>
function dpCount() {
  var seen = null;
  try { seen = localStorage.getItem('dp_counted'); } catch (e) {}
  if (seen) return;
  window.goatcounter.count({path: '/dietplan-app/'});
  try { localStorage.setItem('dp_counted', '1'); } catch (e) {}
}
fetch('https://dietplan.goatcounter.com/counter/TOTAL.json')
  .then(function (r) { return r.ok ? r.json() : null; })
  .then(function (d) {
    if (d && d.count) document.getElementById('visitors').textContent = '지금까지 ' + d.count + '명이 다녀갔어요';
  }).catch(function () {});
</script>

참여해 주시는 분께 부탁드립니다.

1. 앱을 설치하고 **2주 동안** 써 주세요.
   - **체중**: 체중계 앱이나 건강 앱(iPhone), Health Connect(Android)에 평소처럼 기록합니다.
   - **식단**: 먹은 끼니를 앱에 기록합니다. 계획을 짰다면 「계획대로 먹음」을 누르면 됩니다.
2. 2주가 지나면 **설정 › 베타 리포트 보내기**를 누릅니다.
3. **메일로 베타 리포트 보내기**를 누르면 받는 사람과 내용이 채워진 메일이 열립니다. 보내기만 누르세요.
   음식 이름이나 체중은 들어가지 않고 기록 개수만 보내집니다.

<table>
<tr>
<td align="center" width="33%"><img src="assets/beta-settings.jpg" width="220" alt="설정의 베타 리포트 보내기"><br>① 설정 › 베타 리포트 보내기</td>
<td align="center" width="33%"><img src="assets/beta-report.jpg" width="220" alt="메일로 베타 리포트 보내기 버튼"><br>② 메일로 베타 리포트 보내기</td>
<td align="center" width="33%"><img src="assets/beta-mail.jpg" width="220" alt="작성된 메일"><br>③ 보내기</td>
</tr>
</table>

<details>
<summary><b>설치 방법</b> (Android / iPhone)</summary>

<p><b>Android</b> (Android 9 이상, 갤럭시 등)</p>
<ol>
<li>폰에서 위 Android 버튼을 눌러 파일을 받습니다.</li>
<li>받은 파일을 엽니다. "출처를 알 수 없는 앱" 설치를 묻으면 이 브라우저(또는 내 파일)에서의 설치를 허용합니다.</li>
<li>Play 프로텍트 경고가 뜨면 "무시하고 설치"를 누릅니다. Play 스토어를 거치지 않은 앱이라 뜨는 안내입니다.</li>
<li>새 버전이 나오면 같은 버튼으로 받아 다시 설치합니다. 기록은 그대로 남습니다.</li>
</ol>
<p>받은 파일이 진짜인지 확인하고 싶으면 파일 지문(SHA-256)을 비교해 보세요. 현재 버전(0.1, 빌드 2)의 지문은 다음과 같습니다.<br>
<code style="word-break:break-all">342f2cd908448c9fd903511a2701a3f917223d69a16bf7d83735b2a1d0de5f04</code></p>
<p>체중과 활동량은 Health Connect로 읽습니다. 처음 열 때 접근을 허용해 주세요.</p>

<p><b>iPhone</b> (iOS 18 이상)</p>
<ol>
<li>App Store에서 <b>TestFlight</b> 앱을 설치합니다. Apple이 만든 베타 테스트용 앱입니다.</li>
<li>iPhone에서 위 iPhone 버튼을 누르고, TestFlight에서 <b>수락</b>과 <b>설치</b>를 누릅니다.</li>
<li>새 버전이 나오면 TestFlight에서 업데이트를 누릅니다. 기록은 그대로 남습니다.</li>
</ol>
</details>

## 이 앱을 만든 이유

다이어트는 덜 먹기만 하면 되는 일이 아니었습니다. 너무 적게 먹으면 오래 못 가고, 영양이 모자라면 몸이 버티기 어렵고, 다이어트 식품만 사다 보면 식비가 늘어납니다. 칼로리, 영양, 식비를 함께 맞춰야 오래 갈 수 있다고 생각해서 이 앱을 만들었습니다.

매번 그때그때 고르면 셋을 다 챙기기 어렵습니다. 그래서 늘 먹는 음식으로 한 주를 미리 짜 둡니다. 그러면 하루 칼로리와 탄단지, 이번 주 식비가 한눈에 보입니다. 기록은 「계획대로 먹음」 한 번이면 되고, 장 볼 목록도 나옵니다.

## 이런 분께 맞습니다

- 평일 식사가 거의 정해져 있는 분 (닭가슴살, 샐러드, 도시락처럼 자주 먹는 것이 있는 분)
- 쿠팡·마트에서 같은 제품을 반복해서 사는 분
- 숫자로 확인해야 마음이 놓이는 분

## 이렇게 활용하세요

아래 화면은 iPhone 버전입니다. Android 버전은 화면 모양이 조금 다릅니다.

<table>
<tr>
<td width="40%" align="center"><img src="assets/intro.png" width="220" alt="첫 실행 안내"></td>
<td>
<h3>1. 첫날 — 자주 먹는 음식 3개 등록</h3>
<p>음식 탭에서 평소 자주 먹는 음식을 3개 이상 등록합니다. 포장 음식은 영양성분표를 사진으로 찍으면 칼로리와 탄단지가 채워집니다. 가격과 구매처를 넣어 두면 식비와 장바구니가 계산됩니다.</p>
<p>등록 전에는 기본 음식(1,300여 가지)으로 계획을 짤 수 있습니다.</p>
</td>
</tr>
<tr>
<td align="center"><img src="assets/goal.png" width="220" alt="목표 설정"></td>
<td>
<h3>2. 목표 — 감량 속도만 고르기</h3>
<p>감량 속도를 고르면 목표 칼로리는 자동으로 계산됩니다. 처음엔 키·나이·활동으로 시작하고, 체중과 식사 기록이 3주쯤 쌓이면 내 실제 변화로 맞춰 갑니다.</p>
<p>체중은 iPhone은 건강 앱, Android는 Health Connect에 기록된 값을 씁니다. 체중계 앱이나 삼성 헬스·핏빗 등에서 기록한 체중이 들어오고, 스마트워치가 없어도 쓸 수 있습니다.</p>
</td>
</tr>
<tr>
<td align="center"><img src="assets/plan.png" width="220" alt="한 주 계획"></td>
<td>
<h3>3. 주말 — 다음 주 계획 짜기</h3>
<p>계획 탭에서 초안을 누르면 등록한 음식과 세트로 끼니를 채웁니다. 마음에 안 드는 칸은 바꾸고, 외식할 끼니는 외식으로 정해 둡니다.</p>
<p>하루 칼로리와 식비, 이번 주 예상 감량이 바로 보입니다. 가격이 없는 음식이 섞이면 식비에 「+」가 붙습니다.</p>
</td>
</tr>
<tr>
<td align="center"><img src="assets/shop.png" width="220" alt="장바구니"></td>
<td>
<h3>4. 장 보기 — 장바구니</h3>
<p>계획에 필요한 것을 구매처별로 모아 "4회분 → 1묶음(5회분)"처럼 몇 묶음 사면 되는지와 금액을 알려 줍니다. 산 것은 체크하고, 목록은 카톡이나 메모로 보낼 수 있습니다.</p>
</td>
</tr>
<tr>
<td align="center"><img src="assets/today.png" width="220" alt="오늘 화면"></td>
<td>
<h3>5. 평일 — 계획대로 먹음, 한 번</h3>
<p>계획대로 먹었으면 오늘 화면에서 「계획대로 먹음」을 한 번 누르면 기록이 끝납니다. 다르게 먹었으면 이름으로 검색하거나 목록에서 골라 여러 개를 한 번에 담습니다.</p>
<p>오늘 화면의 노란 띠는 적정 범위입니다. 너무 적게 먹은 날도 알려 줍니다.</p>
</td>
</tr>
</table>

### 6. 주말마다 — 목표 보기

오늘 화면의 「목표 보기」에서 체중 추세와 감량 속도별 8주 예상을 확인하고, 다음 주 계획에 반영합니다.

## 스마트폰 기본 기능과 이어집니다

- **건강 데이터** — 체중·활동 칼로리를 읽습니다. iPhone은 건강 앱, Android는 Health Connect를 씁니다. iPhone에서는 먹은 영양과 물도 건강 앱에 기록합니다.
- **캘린더** — 계획을 「식단 계획」 캘린더에 끼니와 음식 이름만 깔끔하게 넣고, 일정을 누르면 앱의 그날 계획이 열립니다.
- **글자 인식** — 영양성분표 사진으로 음식 등록.
- **문장 기록 (iPhone)** — Apple Intelligence 지원 기종에서는 "점심에 김밥 한 줄이랑 라면 반 개"처럼 문장으로 기록.
- **홈 화면 위젯 (Android)** — 남은 칼로리, 다음 끼니 계획을 앱을 열지 않고 확인하고 「계획대로 먹음」을 누릅니다.
- 가입·로그인 없이 바로 씁니다.

## 문의

- [개인정보처리방침](privacy.html)
- <a class="mail" href="#" data-u="3010smaertsybdetnalp" data-d="moc.liamg" title="개발자에게 메일 보내기" aria-label="개발자에게 메일 보내기"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="#6837B8" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" style="vertical-align:middle"><rect x="2" y="4" width="20" height="16" rx="3"/><path d="M3 6l9 7 9-7"/></svg></a>

<p align="center"><sub>© 2026 Planted by streams. All rights reserved.</sub></p>

<!-- 메일 주소 보호: 화면에는 편지 아이콘만 두고, 누를 때만 주소를 조립해 메일 앱을 연다 (봇 수집 방지) -->
<script>
document.querySelectorAll('a.mail').forEach(function (a) {
  a.addEventListener('click', function (e) {
    e.preventDefault();
    var r = function (s) { return s.split('').reverse().join(''); };
    window.location.href = 'mailto:' + r(a.dataset.u) + '\u0040' + r(a.dataset.d);
  });
});
</script>
