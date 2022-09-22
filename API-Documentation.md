<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>

  | get | post | put | delete
-- | -- | -- | -- | --
/info | main page |   |   |  
  |   |   |   |  
/api/v1/users/1 | 1 사용자 조회 | 실행불가 | 1 사용자 수정 | 1 사용자 삭제
/api/v1/users/signup |   | 회원가입 |   |  
/api/v1/users/login |   | 로그인 |   |  
/api/v1/users/logout | 로그아웃 |   |   |  
/api/v1/users/forgot-password |   | 비밀번호 찾기 |   |  
  |   |   |   |  
/api/v1/questions | 질문 전체 조회 | 신규 질문 등록 | 실행불가 | 질문 전체 삭제
/api/v1/questions/1 | 1 질문페이지(투표/답변 포함) 조회 | 실행불가 | 1 질문 수정 | 1 질문 삭제
/api/v1/questions/{questions-id}/answers | 실행불가 | 신규 답변 등록 |   |  
/api/v1/questions/{questions-id}/answers/{answer-id} |   |   | 답변 수정 | 답변 삭제

<!--EndFragment-->
</body>
</html>