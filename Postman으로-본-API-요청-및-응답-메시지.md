## -Create/Add(POST)
### * Create new product
HTTP Method로 POST로 주고 URL을 http://localhost:9090/api/v1/products로 준 후, Body에 새로운 Product의 정보를 넣어주고 Send하면 새로운 Product를 만들 수 있다. 응답 메시지로 만들어진 새로운 Product의 id, name, category, price, manufacturer, unitInStock, description을 보여준다.
![](https://user-images.githubusercontent.com/56513436/85409737-24cd0700-b5a1-11ea-957c-d03731a525fe.JPG)

## -Retrieve/Get(GET)
### * Get full list of products
HTTP Method를 GET으로 주고 URL을 http://localhost: 9090/api/v1/products로 주어 Send하면 응답 메시지로 모든 Product의 정보를 얻을 수 있다.
![](https://user-images.githubusercontent.com/56513436/85409791-37474080-b5a1-11ea-9624-8eb840c0d6c6.JPG)

### * Get details of products with id
HTTP Method를 GET으로 주고 URL을 http://localhost:8080/api/v1/products/{id}로 주고 Send하면 응답 메시지로 해당하는 id를 가진 Product의 정보를 볼 수 있다.
![](https://user-images.githubusercontent.com/56513436/85409842-4928e380-b5a1-11ea-84f7-9c923c6f207e.JPG)

만약, 해당하는 id를 가진 Product가 없다면 404 Not Found 메시지를 보여준다.
![](https://user-images.githubusercontent.com/56513436/85410381-fa2f7e00-b5a1-11ea-9c7b-9659dcffa36e.JPG)

### * Fetch all products of a category
HTTP Method를 GET으로 주고 URL을 http://localhost:9090/api/v1/products/category/{category}로 주고 Send하면 응답 메시지로 해당하는 category를 가진 Product들의 정보를 볼 수 있다.
![](https://user-images.githubusercontent.com/56513436/85410827-85a90f00-b5a2-11ea-8681-cd0455e10098.JPG)

만약, 해당하는 category를 가진 Product가 없다면 204 No Content 메시지를 보여준다.
![](https://user-images.githubusercontent.com/56513436/85410872-98bbdf00-b5a2-11ea-87c8-66f23120e352.JPG)

## -Update(PUT)
### * modify values of product with id
HTTP Method로 PUT을 주고 URL을 http://localhost: 9090/api/v1/products/{id}로 주고 Body에 수정하는 Product의 정보를 넣고 Send하면 해당 id를 가진 Product의 정보가 입력한 정보로 수정된다. 응답 메시지로 수정된 Product의 id, name, category, price, manufacturer, unitInStock, description을 보여준다.
![](https://user-images.githubusercontent.com/56513436/85410443-10d5d500-b5a2-11ea-8877-b6a6a8b6fc8d.JPG)

만약, 해당하는 id를 가진 Product가 없다면 404 Not Found 메시지를 보여준다.
![](https://user-images.githubusercontent.com/56513436/85410499-264aff00-b5a2-11ea-8bd6-3abff20886a9.JPG)

## -Delete(DELETE)
### * delete product with id
HTTP Method를 DELETE로 주고 URL을 http://localhost:9090/api/v1/products/{id}로 주고 Send하면 해당하는 id를 가진 Product가 삭제된다. 해당하는 Product는 삭제되어 응답 메시지로 204 No Content 메시지를 보여준다.
![](https://user-images.githubusercontent.com/56513436/85410559-3662de80-b5a2-11ea-95da-ce44807b6976.JPG)

만약, 해당하는 id를 Product가 없다면 417 Expectation Failed 메시지를 보여준다.
![](https://user-images.githubusercontent.com/56513436/85410594-411d7380-b5a2-11ea-887a-03d3be9760bb.JPG)