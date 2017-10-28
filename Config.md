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
<a href="https://stackblitz.com/edit/ngx-easy-table?embed=1&file=app/components/basic/basic.component.ts" target="_blank">
<img width="187" src="https://github.com/gothinkster/realworld/raw/master/media/edit_on_blitz.png?raw=true" style="max-width:100%;">
</a>