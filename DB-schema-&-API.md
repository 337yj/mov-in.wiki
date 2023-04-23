<br />

## DB schema
<img width="800px" src="https://user-images.githubusercontent.com/94007890/233812362-a2944eba-2810-48a3-969a-5d2fa6809d93.png" />

#### 🌐<a href="https://dbdiagram.io/d/64380d5a8615191cfa8dafc7">DB schema 보러가기</a>

<br /><br /><br />

## 테이블 명세서

<html>
<body>
<!--StartFragment-->

테이블 이름 | 기능
-- | --
User | User 테이블 / User 및 Admin(관리자) 계정 정보 포함 / 프로필, 리뷰, 좋아요 리스트 등 정보 제한 기능
UserGenre | User가 선택한 장르
MovieLike | User가 좋아요한 Movie
ReviewLike | User가 좋아요한 Review
ReviewHate | User가 싫어요한 Review
MovieBookmark | User가 북마크한 Movie
Genre | Genre 테이블
MovieGenre | 각 영화의 Genre
Category | Category 테이블 관리자가 직접 카테고리 설정 가능
MovieCategory | 각 영화의 Category
ReviewReport | 유저가 신고한 Review 관리자가 신고 상태 수정 가능
Movie | Movie 테이블
Staff | Staff 테이블
MovieStaff | 각 영화의 Staff 테이블
Actor | Actor 테이블
MovieActor | 각 영화의 Actor 테이블
MovieReview | 영화 Review 테이블
ReviewEnjoyPoint | Review 중 감상 포인트 테이블
ReviewTension | Review 중 긴장감 지수 테이블
ReviewComment | Review 댓글 테이블
FAQ | FAQ 테이블
FAQComment | FAQ의 댓글 테이블

<!--EndFragment-->
</body>
</html>


<br />
<br />


## API

<img width="1000px" src="https://user-images.githubusercontent.com/94007890/233812849-4fd3f0de-76a1-40f4-8d09-32105e93eb15.png" />

#### 🌐<a href="http://ec2-3-39-25-160.ap-northeast-2.compute.amazonaws.com/api-docs#/">API 보러가기</a>

<br />

- Swagger를 통해 Client와 API 명세 공유

- Request/Response example을 통해 DTO 확인

- JWT를 통한 인증/인가 기능

- Paging 명세를 통한 각종 페이징 기능 구현

- Query 를 통한 Sorting/Filter 기능 구현


<br /><br />

