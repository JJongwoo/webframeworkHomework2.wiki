웹프레임워크 과제2 학점조회 및 수강신청 시스템 입니다. 프로그램의 기본틀은 블랙보드에 올라온 실습동영상을 이용하였습니다.

첫 홈화면에 접근시 권한을 체크하여 로그인이 안돼있으면 로그인을 하게 되어 있습니다. 로그인에 성공하면 홈화면을 볼수 있고 홈화면에는

전체학점 조회, 이수구분별 학점, 2018년도 1학기 수강신청, 수강신청내역 확인의 네가지 기능이 있습니다.

위 네가지 기능은 OfferController클래스에서 처리하며 전체학점조회는 TotalGrade모델과 DividedGrade모델, 이수구분별 학점은 TypeGrade모델, 수강신청 및 조회는 Offer모델을 이용 했습니다. 네가지 기능 모두 컨트롤러에서 DB에 있는 Grade정보에 접근하여 데이터를 연산하는 방법을 이용했습니다.

모델에 저장된 정보를 사용 하는 뷰로써 전체학점조회는 offers.jsp와 detail.jsp, 이수구분별 학점은 typegrade.jsp, 수강신청은 createoffer.jsp와 offercreated.jsp, 수강신청 내역확인은 registerhistoty.jsp를 이용했고 각 뷰는 security-context.xml에 isAuthenticated()(권한이 있을때)만 접근 가능하도록 설정 하였습니다.