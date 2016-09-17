Hướng dẫn QuickStart này mô tả cách xây dựng và chạy ứng dụng Angular 2 đơn giản bằng TypeScript, đồng thời thiết lập môi trường phát triển được sử dụng trong các đoạn code ví dụ trong các hướng dẫn khác sau này.

Xem bài viết gốc tại [đây](https://angular.io/docs/ts/latest/quickstart.html).

Xem slide của nhóm tại [đây](https://drive.google.com/drive/u/0/folders/0B4-b8_Zs1dR-SFV0Uk9BZmkxYzg).

## Tổng quan
Ứng dụng QuickStart có cấu trúc của ứng dụng Angular thực tế và hiển thị thông báo đơn giản:

![My First Angular 2 App](https://angular.io/resources/images/devguide/quickstart/my-first-app.png)

**Thử ngay**. Đây là link của [ví dụ thực tế](https://angular.io/resources/live-examples/quickstart/ts/plnkr.html).

Bạn cũng có thể [clone ứng dụng QuickStart](https://github.com/angular/quickstart/blob/master/README.md) từ GitHub.

### Xây dựng ứng dụng!
- Cài đặt ban đầu: Cài đặt Node.js và npm.
- Bước 1: Tạo và config project.
- Bước 2: Tạo app.
- Bước 3: Tạo component và thêm vào app.
- Bước 4: Chạy app.
- Bước 5: Xác định trang web host app.
- Bước 6: Chạy app.

## Cài đặt ban đầu
Cài đặt Node.js và npm. Ví dụ dưới đây cần node **v5.x.x** hoặc cao hơn, và npm **3.x.x** hoặc cao hơn. Để kiểm tra version, chạy dòng lệnh `node -v` và `npm -v` trên terminal.

## Bước 1: Tạo và config project
### Tạo folder cho project.
    mkdir angular2-quickstart
    cd angular2-quickstart

### Tạo file config
Project Angular thông thường cần các file config sau:
- package.json
`{
  "name": "angular2-quickstart",
  "version": "1.0.0",
  "scripts": {
    "start": "tsc && concurrently \"npm run tsc:w\" \"npm run lite\" ",
    "lite": "lite-server",
    "postinstall": "typings install",
    "tsc": "tsc",
    "tsc:w": "tsc -w",
    "typings": "typings"
  },
  "license": "ISC",
  "dependencies": {
    "@angular/common": "2.0.0-rc.6",
    "@angular/compiler": "2.0.0-rc.6",
    "@angular/compiler-cli": "0.6.0",
    "@angular/core": "2.0.0-rc.6",
    "@angular/forms": "2.0.0-rc.6",
    "@angular/http": "2.0.0-rc.6",
    "@angular/platform-browser": "2.0.0-rc.6",
    "@angular/platform-browser-dynamic": "2.0.0-rc.6",
    "@angular/router": "3.0.0-rc.2",
    "@angular/upgrade": "2.0.0-rc.6",
    "core-js": "^2.4.1",
    "reflect-metadata": "^0.1.3",
    "rxjs": "5.0.0-beta.11",
    "systemjs": "0.19.27",
    "zone.js": "^0.6.17",
    "angular2-in-memory-web-api": "0.0.18",
    "bootstrap": "^3.3.6"
  },
  "devDependencies": {
    "concurrently": "^2.2.0",
    "lite-server": "^2.2.2",
    "typescript": "^1.8.10",
    "typings":"^1.3.2"
  }
}`
- tsconfig.json
`{
  "compilerOptions": {
    "target": "es5",
    "module": "commonjs",
    "moduleResolution": "node",
    "sourceMap": true,
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "removeComments": false,
    "noImplicitAny": false
  }
}`
- typings.json
`{
  "globalDependencies": {
    "core-js": "registry:dt/core-js#0.0.0+20160725163759",
    "jasmine": "registry:dt/jasmine#2.2.0+20160621224255",
    "node": "registry:dt/node#6.0.0+20160831021119"
  }
}`
- systemjs.config.js
`(function (global) {
  System.config({
    paths: {
      // paths serve as alias
      'npm:': 'node_modules/'
    },
    // map tells the System loader where to look for things
    map: {
      // our app is within the app folder
      app: 'app',
      // angular bundles
      '@angular/core': 'npm:@angular/core/bundles/core.umd.js',
      '@angular/common': 'npm:@angular/common/bundles/common.umd.js',
      '@angular/compiler': 'npm:@angular/compiler/bundles/compiler.umd.js',
      '@angular/platform-browser': 'npm:@angular/platform-browser/bundles/platform-browser.umd.js',
      '@angular/platform-browser-dynamic': 'npm:@angular/platform-browser-dynamic/bundles/platform-browser-dynamic.umd.js',
      '@angular/http': 'npm:@angular/http/bundles/http.umd.js',
      '@angular/router': 'npm:@angular/router/bundles/router.umd.js',
      '@angular/forms': 'npm:@angular/forms/bundles/forms.umd.js',
      // other libraries
      'rxjs':                       'npm:rxjs',
      'angular2-in-memory-web-api': 'npm:angular2-in-memory-web-api',
    },
    // packages tells the System loader how to load when no filename and/or no extension
    packages: {
      app: {
        main: './main.js',
        defaultExtension: 'js'
      },
      rxjs: {
        defaultExtension: 'js'
      },
      'angular2-in-memory-web-api': {
        main: './index.js',
        defaultExtension: 'js'
      }
    }
  });
})(this);
`

Tạo các file này trong folder gốc của project.

Tìm hiểu thêm về file config tại [Npm Package Configuration](https://angular.io/docs/ts/latest/guide/npm-packages.html) và [TypeScript Configuration](https://angular.io/docs/ts/latest/guide/typescript-configuration.html#tsconfig)

### Cài đặt các package
Sử dụng npm từ command line, cài đặt các package được liệt kê trong `package.json`:

    npm install

Thông báo lỗi - màu đỏ - có thể xuất hiện trong khi cài đặt, và bạn có thể thấy thông báo `npm WARN` nữa. Miễn là không có thông báo `npm ERR!` ở cuối, bạn được cho là đã cài đặt thành công.

Nếu không có folder `typings` tại thư mục gốc sau khi chạy `npm install`, bạn cần cài với dòng lệnh sau:

    npm run typings install

Giờ bạn đã sẵn sàng để code!

## Bước 2: Tạo app
Bạn tạo app Angular từ các khối chức năng liên hệ gần nhau với [NgModules](https://angular.io/docs/ts/latest/guide/ngmodule.html). Angular bản thân tự chia thành các Angular Module. Điều này giúp cho giữ kích thước payload nhỏ vì chỉ cần import các phần của Angular mà app cần.

Mỗi app Angular cần có ít nhất một module: _root module_, ở đây là `AppModule`.

**Tạo folder app** trong folder gốc:

    mkdir app


Tạo file `app/app.module.ts` với nội dung sau:

    import { NgModule }      from '@angular/core';
    import { BrowserModule } from '@angular/platform-browser';
    
    @NgModule({
        imports:      [ BrowserModule ]
    })
    export class AppModule { }

Đây là đầu vào của app.

Vì app QuickStart là một web app chạy trên trên browser, root module cần import `BrowserModule` từ `@angular/platform-browser` trong mảng `imports`.

Đây là lượng code nhỏ nhất cần cho một app siêu nhỏ chạy trên browser.

App QuickStart không làm gì khác nữa, nên bạn không cần các module khác. Trong thực tế, bạn sẽ cần import `FormModule` cũng như `RouteModule` hay `HttpModule`. Chúng được giới thiệu trong [Tour of Heroes Tutorial](https://angular.io/docs/ts/latest/tutorial/).

## Bước 3: Tạo component và thêm vào app
Mọi app Angular cần ít nhất một component: _root component_, ở đây là `AppComponent`.

Component là những khối cơ bản tạo nên app Angular. Một component điều khiển một phần màn hình - một _view_ - thông qua các template liên kết.

**Tạo file component** `app/app.component.ts` với nội dung sau:

    import { Component } from '@angular/core';

    @Component({
        selector: 'my-app',
        template: '<h1>My First Angular 2 App</h1>'
    })
    export class AppComponent { }

App QuickStart có cấu trúc cần thiết với bất kỳ các component Angular nào khác:
- **import**
- **@Component decorator**
- **Component class**

Bạn _export_ class `AppComponent` để bạn có thể _import_ nó vào app bạn vừa tạo.

Sửa file `app/app.module.ts` để import `AppComponent` và thêm vào trường declarations và bootstrap trong `NgModule` decorator:

    import { NgModule }      from '@angular/core';
    import { BrowserModule } from '@angular/platform-browser';
    import { AppComponent }   from './app.component';
    @NgModule({
        imports:      [ BrowserModule ],
        declarations: [ AppComponent ],
        bootstrap:    [ AppComponent ]
    })

    export class AppModule { }

## Bước 4: Chạy app
Tạo file `app/main.ts` sau:
`import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app.module';
const platform = platformBrowserDynamic();
platform.bootstrapModule(AppModule);
`

## Bước 5: Định nghĩa trang web host ứng dụng
Tạo file `index.html` trong folder gốc:
`<html>
  <head>
    <title>Angular 2 QuickStart</title>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="styles.css">
    <!-- 1. Load libraries -->
     <!-- Polyfill(s) for older browsers -->
    <script src="node_modules/core-js/client/shim.min.js"></script>
    <script src="node_modules/zone.js/dist/zone.js"></script>
    <script src="node_modules/reflect-metadata/Reflect.js"></script>
    <script src="node_modules/systemjs/dist/system.src.js"></script>
    <!-- 2. Configure SystemJS -->
    <script src="systemjs.config.js"></script>
    <script>
      System.import('app').catch(function(err){ console.error(err); });
    </script>
  </head>
  <!-- 3. Display the application -->
  <body>
    <my-app>Loading...</my-app>
  </body>
</html>
`

## Bước 6: Xây dựng và chạy ứng dụng
Mở terminal và chạy dòng lệnh sau:
`npm start`
