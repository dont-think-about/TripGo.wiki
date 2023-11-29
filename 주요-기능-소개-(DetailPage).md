# 👭 DetailPage

## ✔️ 축제 , 관광 명소 상세 정보 
- 목록 화면으로부터 전달 받은 contentId와 공통정보 API를 통해 상세 정보를 가져온다.
- 축제 : (이미지  , 축제 이름 , 기간 , 주소 , 전화번호 , 홈페이지 , 평점 , 길찾기)
- 관광 명소 : (이미지 , 관광지 이름 , 상세 설명 , 주소 , 전화번호 , 홈페이지 , 평점 , 길찾기)
- 값이 없는 경우에는 '정보가 없습니다.' 라고 표시한다.

---

## ✔️ 좋아요 (하트) 버튼
- 좋아요 (하트) 버튼 클릭시 데이터베이스(FireBase FireStore)에 해당 축제 정보를 저장한다.
- (로그인 되어있지 않을때) 좋아요 (하트) 버튼을 눌렀을 때 , 스낵바를 띄우고 스낵바 우측에 로그인 페이지로 들어가는 버튼을 두어 , 로그인을 유도한다.

---

## ✔️ 경로 안내
- (자차 경로 클릭 시) Kakao Map API를 활용하여 현재 위치에서 여행 장소까지 카카오  네비게이션이 실행이 된다.
- (대중교통 경로 클릭 시) Kakao Map API를 활용하여 현재 위치에서 여행 장소까지 빠른 시간 순서로 대중교통 추천이 된다.


---

## ✔️ 캘린더 일정 추가
- Material Calendar View를 사용하여 날짜 구간을 선택 후 데이터베이스(FireBase)에 내 일정을 저장한다.
- 일정 추가 시 해당하는 날짜에 다른 일정이 있다면 다른 날짜를 선택 하도록 알림 메세지를 보여준다.
- (축제 상세에만 적용) 축제에 해당하는 기간이 아닌 다른 기간 클릭 시 다른 날짜를 선택하는 알림 메세지를 보여준다.
- (로그인 되어있지 않을 때) 일정 추가 버튼을 눌렀을 때 , 스낵바를 띄우고 스낵바 우측에 로그인 페이지로 들어가는 버튼을 두어 , 로그인을 유도한다.



## 📷 View
<details>
    <summary>Image</summary>
    <img src="https://github.com/dont-think-about/TripGo/assets/139090280/29691cfb-1199-403d-97d3-b069d754c5e8" alt="KakaoTalk_20231115_235918493_04" width="300">
    <img src="https://github.com/dont-think-about/TripGo/assets/139090280/0dfb2dfa-620e-4b09-9c17-120007054dd2" alt="KakaoTalk_20231115_235918493_02" width="300">
    <img src="https://github.com/dont-think-about/TripGo/assets/139090280/050c572d-b321-485c-8eec-9ea2685bf0e7" alt="KakaoTalk_20231115_235918493_01" width="300">
    <img src="https://github.com/dont-think-about/TripGo/assets/139090280/8fda23db-15f1-4336-b834-7faaefb8d474" alt="KakaoTalk_20231115_235918493" width="300">

</details>









