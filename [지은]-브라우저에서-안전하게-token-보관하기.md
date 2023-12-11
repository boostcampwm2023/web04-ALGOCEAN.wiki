<html>
<body>
<!--StartFragment--><h2>토큰 종류</h2>
<h3>Access Token</h3>
<ul>
<li>사용자를 인증하는 용도의 토큰</li>
<li>30분 정도의 유효기간</li>
<li>private 변수에 저장</li>
</ul>
<h3>Refresh Token</h3>
<ul>
<li>access token이 만료되면 access token을 재발급하는 용도의 토큰</li>
<li>7일 정도의 유효기간</li>
<li>cookie or DB에 저장
<ul>
<li>
<p>DB에 저장하는 방식</p>
<p>Refresh Token 값을 DB에 저장하고, 클라이언트는 해당 Refresh Token에 대한 인덱스 값을 쿠키나 로컬 스토리지에 저장.</p>
<p>Refresh Token이 노출되지 않기에 보안상 더욱 안전.
인덱스 값을 사용자 아이디 등의 추가 값으로 해시처리하면 더더욱 안전.</p>
<p>또한 Refresh Token이 DB에 있기 때문에 탈취되어도 바로 폐기 처리가 가능.</p>
<blockquote>
<p><strong>쿠키는 안전한가?</strong>
아니. CSRF 공격에 취약하다.
이를 조금이라도 방지하기 위해 RTR(Refresh Token Rotation) 방식을 도입하기도 한다.</p>
</blockquote>
</li>
</ul>
</li>
</ul>
<h2>토큰 저장 가능 장소</h2>
<h3>1. local storage 및 session storage</h3>

장점 | 단점
-- | --
간편하게 저장 및 접근 가능 | XSS (Cross-Site Scripting) 공격에 취약
새로고침 및 탭을 닫았다 켜도 값 유지 | 세션 스토리지의 데이터를 다른 탭이나 창에서 공유 가능


<h3>결론</h3>
<ul>
<li><strong>access token</strong> : 전역 컨텍스트에 저장</li>
<li><strong>refresh token</strong> : server에서 cookie에 저장하여 전달(with httponly)</li>
</ul>
<h3>번외) 멘토님 조언</h3>
<p><strong>우리팀이 선택한 방법도 보안에 취약하다.</strong></p>
<p>refresh token은 클라이언트에서 노출이 되어서는 안된다.
refresh token을 서버에서 관리하는 방안에 대해서 고려해 보아라.</p>
<h2>시나리오</h2>
<ol>
<li>
<p><strong>로그인</strong></p>
<ul>
<li>서버가 클라이언트에게 access token과 refresh token을 제공</li>
<li>클라이언트가 access token을 private 변수에 저장. refresh token은 쿠키에 담긴 것을 사용.</li>
</ul>
</li>
<li>
<p><strong>새로고침</strong></p>
<blockquote>
<p>로그인 여부에 대한 값을 boolean으로 localstorage에 저장</p>
</blockquote>
<blockquote>
<p><code>accesstoken</code>은 header: Authorization에 담아 보내야 하며,
<code>refreshtoken</code>은 자동으로 브라우저 쿠키에 담겨져 보내진다.</p>
</blockquote>
<ul>
<li>로그인 여부에 대한 값을 바탕으로 화면 먼저 랜더링</li>
<li>랜더링과 동시에 비동기적으로 refresh token을 통해 access token을 요청하는 API를 서버로 전송
<ol>
<li>
<p>refresh token이 아직 만료되지 않았다면</p>
<p>정상적으로 access token 발급 &amp; private 변수에 저장.</p>
</li>
<li>
<p>refresh token이 만료되었다면</p>
<p>사용자를 로그인 페이지로 강제 이동</p>
</li>
</ol>
</li>
</ul>
</li>
<li>
<p><strong>사용자 인증이 필요한 요청</strong></p>
<ul>
<li>access token을 헤더에 실어서 서버로 API 전송
<ol>
<li>
<p>access token이 아직 만료되지 않았다면</p>
<p>정상적으로 API 요청 마무리</p>
</li>
<li>
<p>access token이 만료되었다면</p>
<p>refresh token을 통해 access token을 재발급받는 API 요청</p>
<ol>
<li>
<p>refresh token이 아직 만료되지 않았다면</p>
<p>정상적으로 access token 발급 &amp; private 변수에 저장.</p>
</li>
<li>
<p>refresh token이 만료되었다면</p>
<p>사용자를 로그인 페이지로 강제 이동</p>
</li>
</ol>
</li>
</ol>
</li>
</ul>
</li>
<li>
<p><strong>로그아웃</strong></p>
<ul>
<li>로그아웃 요청 API를 보내기
<ul>
<li>현재는 로그아웃 API가 없기 때문에, access token과 refresh token을 삭제하면 됨</li>
</ul>
</li>
</ul>
</li>
</ol>
<!-- notionvc: 3ca4a922-a6e7-4709-b56b-df7b60298a76 --><!--EndFragment-->
</body>
</html>