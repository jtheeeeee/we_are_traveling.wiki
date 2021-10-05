## 📌 API
로그인 POST /api/login {‘id’:’id’, ‘password’:’password’} url 리다이렉트(main)
좋아요 POST /api/like {‘userid’:’userid’, ‘content_id’:’content_id’} {‘like’:’Boolean’} 
스크랩 POST /api/scrap {‘userid’:’userid’, ‘content_id’:’content_id’} {‘scrap’:’Boolean’} 
댓글 POST /api/comment {‘userid’:’userid’, ‘content_id’:’content_id’, ‘comment’:’comment’} 저장된내용

## 📌 와이어프레임
### 로그인
![KakaoTalk_20211005_155205327](https://user-images.githubusercontent.com/37091602/135975858-324a2903-7b2b-44de-89a5-69982d0f8de6.jpg)