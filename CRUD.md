- 데이터 입력하기와 PreparedStatement
입력할 sql문 INSERT 예시)
String title = "자바란 무엇인가?";
String writerID = "kyk5";
String content = "test content5";
String files = "";

String sql = "INSERT INTO NOTICE (title, writer_id, content, files) VALUES(?, ?, ?, ?)";  -> ?로 설정한다.

PreparedStatement ppstmt = con. prepareStatement(sql); -> ?를 채워주는 문장이다. 
                                                                                   PreparedStatement는 값을 채워놓기위해 미리 sql문을 준비해 실행하는 것이다.
ppstmt.setString(1, title);      -> 첫번째 인덱스인 1은 VALUES의 첫번째 값을 넣는 인덱스를 말한다.
ppstmt.setString(2, writerId);
ppstmt.setString(3, content);
ppstmt.setString(4, files);

ppstmt.executeUpdate(); -> 업데이트 실행 (rs은 데이터 쿼리만 사용한다. 업데이트는 필요없기에 int로 반환된다. 즉 잘 됐는지 확인하려면 itn result =으로 출력시켜서 확인가능)
(executeUpdate();는 INSERT, UPDATE, DELETE를 사용할 때 사용)
(PreparedStatement도 쿼리문이 있는데 executeQuery(); 처럼 안에 sql을 넣지 않음 SELECT를 실행할 때 사용)
실행하면 잘 삽입된다.
		
- 데이터 수정하기
* 데이터 수정 쿼리 준비하기
SQL에서의 수정 예시문)
UPDATE NOTICE 
SET
	TITLE='TEST5',
	CONTENT='HAHAHA',
	FILES=''
WHERE  ID=5
(업데이트 수정할 컬럼 선정이 중요)

* 이클립스에서 
String title = "Test5";
String content = "HAHAHA";
String files = "";
int ind = 5;

String sql = "UPDATE NOTICE "
		+ "SET"
		+ "	TITLE=?,"
		+ "	CONTENT=?,"
		+ "	FILES=?"
		+ "WHERE  ID=?";

PreparedStatement ppstmt = conn.prepareStatement(sql);
ppstmt.setString(1, title);
ppstmt.setString(2, content);
ppstmt.setString(3, files);
ppstmt.setInt(4, id);

- 데이터 삭제하기
* 이클립스에서
int id = 27;
String sql = "DELETE NOTICE WHERE ID=?";
				
PreparedStatement ppstmt = conn.prepareStatement(sql);
ppstmt.setInt(1, id);


- CRUD 하나로 통합
패키지명을 클래스 자체를 식별될 수 있도록 지어야한다.
src -> new -> class(클래스가 생성되면 자동으로 패키지도 생성하기에)
클래스 이름은 서비스 이름을 정의하고 
패키지명은 사용하는 도네임의 이름으로 정의하자
패키지명은 중복되는 클래스명을 방지하기위해 클래스를 식별하는 이름을 확장한 것이다.

또한 속성이 있을 때 속성들을 담을 수 있는 그릇의 단위가 필요한데
-> 또 다른 패키지 생성 패키지명 ex) com.kyk.app.entity
    private로 필요한 속성 정의하고 오른쪽클릭 -> source -> generate 겟터셋터 -> 속성선택
    super()지우기
-> 이 속성들을 초기화하면서 사용해야하므로 오른쪽 클릭 -> source -> generate constructor using Fields
담을 그릇을 사용하려면 import 그릇을 담았던 패키지명.클래스이름;

맨 위에 private로 JDBC드라이버, url, 계정 id, pwd 전역변수로 선언
