Welcome to the ngx-easy-table wiki!

For advanced customization see:

<a href="https://stackblitz.com/edit/ngx-easy-table?embed=1&file=app/components/basic/basic.component.ts" target="_blank">
<img width="187" src="https://github.com/gothinkster/realworld/raw/master/media/edit_on_blitz.png?raw=true" style="max-width:100%;">
</a>

# Installation

### app.module.ts

```typescript
import {BrowserModule} from '@angular/platform-browser';
import {NgModule} from '@angular/core';

import {AppComponent} from './app.component';
import {TableModule} from 'ngx-easy-table';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    TableModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule {
}

```

### app.component.html

```html
<ng2-table [configuration]="configuration"
           (event)="eventEmitted($event)">
</ng2-table>
```

### app.component.ts

```ts
import { Component } from '@angular/core';
import {ConfigurationService} from './configuration.service';

@Component({
  selector: 'my-app',
  templateUrl: './app.component.html',
  styleUrls: [ './app.component.css' ],
  providers: [ConfigurationService],
})
export class AppComponent  {
  constructor(public configuration: ConfigurationService) {}
}

```


### config-service.ts:

```typescript
import { Injectable } from '@angular/core';
import { Config } from 'ngx-easy-table/app/model/config';

@Injectable()
export class ConfigurationService implements Config {
  public searchEnabled = false;
  public orderEnabled = true;
  public globalSearchEnabled = false;
  public footerEnabled = false;
  public paginationEnabled = false;
  public exportEnabled = false;
  public clickEvent = true;
  public selectRow = true;
  public selectCol = false;
  public selectCell = false;
  public resourceUrl = 'https://www.json-generator.com/api/json/get/ciRBhHznFK';
  public data = [];
  public httpHeaders = new HttpHeaders();
  public rows = 10;
  public columns: string[] = [];
  public hiddenColumns = new Set([]);
  public additionalActions = false;
}
```

### .angular-cli.json
```js
"styles": [
        "../node_modules/ngx-easy-table/spectre.css",
        "../node_modules/ngx-easy-table/spectre-icons.css",
      ],
```
or

### src/styles.scss

```css
@import "~ngx-easy-table/spectre.css";
@import "~ngx-easy-table/spectre-icons.css";
```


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


  