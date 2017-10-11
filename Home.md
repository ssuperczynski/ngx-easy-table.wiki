Welcome to the ngx-easy-table wiki!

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
| resourceUrl         |            | public resourceUrl = "api/v1/persons.json"; |
| rows                |            | public rows = 10;                           |
| columns             | string[]   | public columns: string[] = [];              |
| columns             | Set(<string>)| public hiddenColumns = new Set(['phone']);  |

  