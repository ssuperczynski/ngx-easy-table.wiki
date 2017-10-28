### Available config settings:

| field               |  options   | example                                     |
|---------------------|:----------:|---------------------------------------------|
| searchEnabled       | true false | public searchEnabled = true;                |
| exportEnabled       | true false | public exportEnabled = true;                |
| orderEnabled        | true false | public orderEnabled = true;                 |
| paginationEnabled   | true false | public paginationEnabled = true;            |
| globalSearchEnabled | true false | public globalSearchEnabled = true;          |
| clickEvent          | true false | public clickEvent = true;                   |
| selectRow           | true false | public selectRow = true;                    |
| selectCol           | true false | public selectCol = true;                    |
| selectCell          | true false | public selectCell = true;                   |
| resourceUrl         | string     | public resourceUrl = "https://www.json-generator.com/api/json/get/ceVvFoDEeq"; |
| rows                | number     | public rows = 10;                           |
| columns             | string[]   | public columns: string[] = [];              |
| columns             | Set(<string>)| public hiddenColumns = new Set(['phone']); |
| additionalActions   | true false | public additionalActions = true;            |
| data                | []         | public data = [{'foo': 'bar'}, {'foo': 'baz'}];            |
| httpHeaders         | Object | public httpHeaders = new HttpHeaders({ 'Authorization': 'Bearer token' });|

Each config is described on:
