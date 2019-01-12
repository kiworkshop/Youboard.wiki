## Flask and DB structure

### SQL(RDBMS) vs. NOSQL 
* SQL(Oracle, MySQL...) a.k.a RDBS(relational ~ ) 
* NOSQL(mongoDB... etc)

  - json으로 key - value 로 저장한다.  내부적으로는 binary로 저장.

  - Database - Collections - Documents - Fields ({key: value}) 구조가 됨. (table - row - column과 비슷)
* [그림참고](http://bigdata.black/infrastructure/storage/sql-nosql-differences/)

### Flask + DB?
* RDBS를 쓰려면 SQLAlchemy 라는 python 툴킷을 씁니다.(우리는 쓰지않음)
* NoSQL은 **Pymongo** 를 씁니다. 

  - mongoDB에 접근하기 위한 driver. 

  - python object를 mongo object로 변환, vice versa. 

  - mongoAlchemy 라는 것도 있지만 Pymongo를 쓰기로

* [참고 youtube tutorial](https://www.youtube.com/watch?v=rGER0KDdJqI&index=3&list=PLXmMXHVSvS-Db9KK1LA7lifcyZm4c-rwj) 

  - flask.ext.pymongo대신에 [Flask-PyMongo](https://flask-pymongo.readthedocs.io/en/latest/) 를 import해야합니다.

  - mongoDB서버는?! _-- 고민해봐야합니다..!!(TODO) _


