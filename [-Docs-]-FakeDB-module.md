# Introduction
FakeDB는 HTTP서버의 기능 중 Database 연동 기능을 In-memory Test하기 위해 만들어진 모듈입니다. FakeDB를 이용하면 개발 단계에서 따로 DB를 올리고 격리할 필요 없이 Go의 `testing`모듈을 통해 DB와의 연동을 test하고 높은 수준의 프로젝트 coverage를 유지할 수 있습니다.
  
FakeDB 객체는 쿼리를 입력 받아 MySQL과 유사하게 동작하도록 설계되었습니다. `fakedb`모듈을 `import`하여 사용할 수 있고 사용에 관한 예시 코드는 `fakeDB_test.go`를 통해 확인할 수 있습니다.

## Quick Guide
`InitFakeDB()` 함수를 통해 객체를 생성할 수 있습니다.  
```go
fakedb := InitFakeDB()
```
  
이렇게 생성된 객체는 `fakedb.Query()`메소드를 이용해 쿼리를 분석하게 할 수 있습니다. 입력으로 주어지는 query는 `string`타입이어야 합니다.
```go
var q string = "CREATE DATABASE FakeDB"
db_msg := fakedb.Query("CREATE DATABASE " + fakedbName)
```
  
`fakedb.Query()`메소드는 `DBMessage` 타입의 결과를 반환합니다. 이 결과에는 테스트 분석에 필요한 여러 정보들이 함께 들어 있어 원하는 정보를 추출하여 분석합니다. 자세한 부분은 `fakeDB_Message.go` 파일의 [내용](https://github.com/hyun06000/go-backend-with-cleancode-and-tdd/blob/main/fakeDB/fakeDB_Message.go)을 통해 확인할 수 있습니다.
  
`DBMessage` 타입의 결과가 아닌 DB의 내용을 직접 조회하기 위해서는 아래와 같은 방식으로 접근이 가능합니다.
```go
fakedb := InitFakeDB()
Database := fakedb.MySQL[DBName("DBName")]
Table := Database[TBName("TBName")]
Column := Table[ColumnName("ColumnName")]
```

`fakedb.MySQL`,`Database`, `Table`은 `map` 타입으로 구성되어 있어 `key`를 통한 호출이 가능합니다. 이렇게 추출된 `Column`의 타입은 `Type`과 `contentList`를 포함하는 `struct`입니다. 자세한 부분은 `fakeDB.go` 파일의 [내용](https://github.com/hyun06000/go-backend-with-cleancode-and-tdd/blob/main/fakeDB/fakeDB.go)을 통해 확인할 수 있습니다.

## Query String
`fakedb.Query()`메소드에는 반드시 `string` 타입의 쿼리문이 입력되어야 합니다.
띄어쓰기를 통한 아래의 조합을 통해 쿼리문을 완성할 수 있습니다.
`<>`으로 표기된 부분은 사용자가 원하는 `string`을 띄어쓰기 없이 입력하면 되는 부분입니다.
  
1. SHOW
    1. DATABASE
        > 모든 Database의 이름을 출력한다.
    2. TABLES
        > 현재 Database의 모든 Table 이름을 출력한다.
  
2. CREATE
    1. DATABASE `database name`
        > `<database name>`의 이름을 가진 Database를 생성한다.
    2. TABLE `<table name>` (`<column name>` string, `<column name>` string, ...)
        > 현재 Database에 `<table name>`의 이름을 가진 Table을 생성한다.
  
3. USE <database name>
    > 현재 Database를 `<database name>`으로 변경한다.
  
4. INSERT INTO `<table name>`(`<column name>` string, `<column name>` int, ...) VALUES (`<content>`, `<content>`, ...)
    > 현재 Database중 `<table name>`을 이름으로 가지는 Table의 해당 Column에 `<content>`를 추가한다.
  
5. SELECT
    1. `*` FROM `<table name>`
        > 현재 Database중 `<table name>`을 이름으로 가지는 Table의 모든 내용을 출력한다.
    2. `<column name 1>` FROM `<table name>` `<column name 2> = <content>`
        > `<column name 2> = <content>`의 조건을 만족하는 행을 찾아 `<column name 1>`의 값을 반환한다.