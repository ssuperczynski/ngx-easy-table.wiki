For detailed customisation see:

https://stackblitz.com/edit/ngx-easy-table?file=app%2Fcomponents%2Fbasic%2Fbasic.component.ts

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
<ngx-table [configuration]="configuration"
           [data]="data"
           [columns]="columns"
           (event)="eventEmitted($event)">
</ngx-table>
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
  configuration;
  columns = [
    { key: 'phone', title: 'Phone' },
    { key: 'age', title: 'Age' },
    { key: 'company', title: 'Company' },
    { key: 'name', title: 'Name' },
    { key: 'isActive', title: 'STATUS' },
  ];

  data = []
  constructor() {}
  ngOnInit() {
    this.configuration = ConfigService.config;
    this.data = data;
  }
}

```


### config-service.ts:

```typescript
import { Injectable } from '@angular/core';
import { Config } from './ngx-easy-table/model/config';

@Injectable()
export class ConfigService {
  public static config: Config = {
    searchEnabled: true,
    headerEnabled: true,
    orderEnabled: true,
    globalSearchEnabled: true,
    paginationEnabled: true,
    exportEnabled: false,
    clickEvent: false,
    selectRow: false,
    selectCol: false,
    selectCell: false,
    rows: 10,
    additionalActions: false,
    serverPagination: false,
    isLoading: false,
    detailsTemplate: false,
    groupRows: false,
    paginationRangeEnabled: true,
    collapseAllRows: false,
    checkboxes: false,
  };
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
  