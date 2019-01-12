## Flask and DB structure

### SQL(RDBMS) vs. NOSQL 
* SQL(Oracle, MySQL...) a.k.a RDBS(relational ~ ) 
* NOSQL(mongoDB... etc)
 -- json으로 key - value 로 저장한다.  내부적으로는 binary로 저장.
-- Database - Collections - Documents - Fields ({key: value}) 구조가 됨 
(table - row - column과 비슷)
* [그림참고](http://bigdata.black/infrastructure/storage/sql-nosql-differences/)

### Flask + DB?
* RDBS를 쓰려면 SQLAlchemy 라는 python 툴킷을 씁니다.(우리는 쓰지않음)
* NoSQL은 ....