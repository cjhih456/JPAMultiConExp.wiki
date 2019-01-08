# JPA Multiconnection Example

처리 방식 
1. properties에 DB 정보를 따로 서술한다
2. 해당 데이터베이스별 상세 properties를 별개의 파일로 생성하여 명시한다 ->  DataSource 생성시 용의
3. 해당 properties를 로드하여 DataSource생성( Connection시 DataSource우선순위 지정해주어야함. )
