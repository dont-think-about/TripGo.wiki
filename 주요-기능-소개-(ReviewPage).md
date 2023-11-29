# 👭 ReviewPage

## ✔️ 리뷰 페이지 카테고리
- 상단에 `지역` , `성별` , `나이` , `동반인` 카테고리 클릭 시 해당 리뷰를 화면에 출력한다.
- 조건에 맞는 리뷰가 없을 시 '`조건에 맞는 리뷰가 존재 하지 않습니다..:)`' 라는 문구를 출력한다. 

## 📷 View
<details>
    <summary>Image</summary>
    <img src="https://github.com/dont-think-about/TripGo/assets/139090280/a1efaec4-7964-4024-9d48-9a289828cd1b" alt="KakaoTalk_20231116_114554499" width="300">
    <img src="https://github.com/dont-think-about/TripGo/assets/139090280/4e38de9b-01a1-4a90-bc38-42af7c92679f" alt="KakaoTalk_20231116_114554499_01" width="300">
    <img src="https://github.com/dont-think-about/TripGo/assets/139090280/89e66884-3fc2-4727-a4bf-a7a3bafd4161" alt="KakaoTalk_20231116_114554499_02" width="300">
</details>

## ✔️ 리뷰 목록
- 데이터베이스(FireBase DataBase)로 부터 전달 받은 모든 후기 데이터를 리스트로 화면에 출력한다.
  (`지역` , `축제` 또는 `관광 명소 이름` , `별점` , `코멘트` , `태그`)
- SwipeRefreshLayout을 통해 새로운 리뷰를 가져온다.
- 로그인 되었을 때 , 아이템을 클릭하면 후기 상세 화면으로 넘어간다.
- (로그인 되어있지 않을 때) 아이템을 클릭하면 , 스낵바를 띄우고 스낵바 우측에 로그인 페이지로 들어가는 버튼을 두어 , 로그인을 유도한다.

## 📷 View
<details>
    <summary>Image</summary>
    <img src="https://github.com/dont-think-about/TripGo/assets/139090280/2127b23a-bb3e-4708-807c-0b62b407d2f3" alt="KakaoTalk_20231116_115257086" width="300">
</details>

---

## ✔️ 리뷰 상세 화면
- 데이터베이스(FireBase Database)로 부터 전달 받은 모든 후기 데이터를 리스트로 화면에 출력한다.
- (`지역` , `축제` 또는 `관광 명소 이름` , `별점` , `코멘트` , `태그` , `작성자 이미지` , `닉네임`)
- 보여지는 평점은 평균 값을 보여준다. 처음에는 아무런 값도 없으니 0.0점으로 보여진다.
- 공유 버튼 클릭 시 다양한 SNS로 공유를 할 수 있다.
- 홈 버튼 클릭 시 홈 화면으로 돌아간다.
- 닉네임 옆에 작성자 등급이 표시가 된다. 

## 📷 View
<details>
    <summary>Image</summary>
    <img src="https://github.com/dont-think-about/TripGo/assets/139090280/a89c05e2-0aaa-45d5-9046-159388a16792" alt="KakaoTalk_20231116_120516759" width="300">
    <img src="https://github.com/dont-think-about/TripGo/assets/139090280/f8748251-bceb-44da-a52a-1cbb3d0a9ddc" alt="KakaoTalk_20231116_120516759_01" width="300">
    <img src="https://github.com/dont-think-about/TripGo/assets/139090280/b7ba4bac-904d-4638-89ba-1a0136bd0b45" alt="KakaoTalk_20231116_120516759_02" width="300">
</details>





 





