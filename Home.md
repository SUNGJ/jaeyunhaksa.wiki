jaeyunhaksa는 학기별 제가 지금까지 수강환 교과목에 대하여 이수 학점 조회, 이수 구분별 학점 조회, 수강 신청, 수강 신청 조회 기능이 있는 프로젝트 입니다.
 
사용 언어 및 라이브러리는 Java, Spring 4, mysql-connector-java, hivernate-validator, JSP, JSTL 입니다.


빌드 스크립트는 Maven이고 Windows 8.1, STS 3.8.2 (Eclipse Mars.2), JDK 1.8.0, Tomcat 8.0, MySQL 5.1.36 버전의 개발환경에서 개발하였습니다.

 - GradeController.java


 버튼 클릭 시 요청받은 url에 따라 service객체를 호출하고, 처리 후 적절한 view name을 넘겨줍니다.

 - HomeController.java


 home.jsp를 보여줍니다. 

 - GradeDAO.java


 DB를 조회 합니다.

 - GradeMapper.java


 DB에서 조회한 데이터를 모델과 맵핑하는 클래스입니다.

 - Grade.java


 수강 과목 객체입니다.

 - GradeService.java

 사용자의 요청을 수행하는 클래스로 필요에 따라 DAO를 호출하여 받은 결과값을 Controller에게 전달해줍니다.