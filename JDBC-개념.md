- JDBC란(JAVA DATABASE CONNECTIVITY)
SQL을 작성할 수 없는 사람이 
만든 웹/어플리케이셔느이 ui를 통해 간접으로 코드화된 것으로 이용하게한다.

단점은 dbms에 따라 코드화한 것이기에 dbms가 바뀔 시 함수를 모두 수정해야한다.

-> 이를 해결하기 위해 JDBC 등장 
오라클 등을 연결, 접속 도구를 어플리케이션의 사용자가 직접 하지 않게 통합한다.
즉, 코드를 일일히 안 바꾸어도 된다.


* 시작전 준비사항
- JDBC 설치와 프로젝트 연동
1. 각 데이터베이스의 사이트에서 JDBC 설치
2. 프로젝트에 연결하기
   해당 프로젝트 -> build path -> configure build path 
   -> libraies -> JRE System library에서 add External JARs -> 설치한 JDBC 드라이버 jar파일 선택하고 적용


* 작동 순서
1. jdbd와 데이터베이스의 드라이버 로드하기
   코드화 -> Class.forName("oracle.jdbc.driber.OracleDriver");
                 new라는 연산자를 통해 객체화가 아닌 Class.forName을 통해 객체화됨

2. 연결 객체 생성
    코드화 -> Connection con =DriverManager.getConnection(url, "사용자", "비밀번호");  -> url은 어디 서버에 접속할 것인지 / "newlec"은 사용자 / "****"은 비밀번호

3. 문장 실행
    실행도구 코드화  -> Statement st = con.createStatement();

4. 결과 집합
    코드화 -> ResultSet rs = st.executeQuery(sql);

모두 new라는 연산자를 통해 객체화가 아닌 객체화

5. rs.next();
6. String title = rs.getString("title");

Before of File(Bof)
End of File(Eof)

next()를 통해 Bof~Eof의 데이터를 임의의 그릇에 따로 담고 record를 전달한다.


7. rs.close();
8. st.close();
9. con.close();
-> 가장 최근에 연 것부터 닫는다.
