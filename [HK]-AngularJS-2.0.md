
***

# AngularJS 2.0
![](http://www.brainvire.com/wp-content/uploads/Developer%E2%80%99s-Expectations-from-the-Brand-New-AngularJS-2.0-JavaScript-Framework.jpg)
***
Mở đầu về AngularJS 2.0, ở phần này nhóm mình sẽ nói qua các khái niệm về Angular JS, các thành phần trong Angular JS, phân tích ưu và nhược điểm của nó.
## 1. Giới thiệu về AngularJS
### 1.1. AngularJs là gì ?
AnglarJS là một Framework của Javascripts.Đây là một mã nguồn mở, 1 framework cho các ứng dụng web. Được phát triển từ năm 2009, hiện tại được duy trì bởi Google và đã ra mắt phiên bản 2.0.
 
![](https://viblo.asia/uploads/images/ae335feaa22a947570f8d5bac3063dec9d3628b3/c19441269ac000c2bcf728ffd115cdc323509e1f.png)

Nó là 1 thư viện được viết trong JavaScript và thường được sử dụng để xây dựng project Single Page Application (SPA).Nó hoạt động dựa trên các thuộc tính mở rộng HTML (các thuộc tính theo quy tắc của Angular). Đây là một Framework mã nguồn mở hoàn toàn miễn phí và được rất nhiều lập trình viên trên thế giới ưa chuộng và sử dụng. Framework này được thế hệ Web 2.0 phát triển khá mạnh ở nước ngoài, tuy nhiên ở Việt Nam thì vẫn chưa thông dụng.
AngularJS là một framework có cấu trúc cho các ứng dụng web động. Nó cho phép bạn sử dụng HTML như là ngôn ngữ mẫu và cho phép bạn mở rộng cú pháp của HTML để diễn đạt các thành phần ứng dụng của bạn một cách rõ ràng và súc tích. Hai tính năng cốt lõi: Data binding và Dependency injection của AngularJS loại bỏ phần lớn code mà bạn thường phải viết. Nó xảy ra trong tất cả các trình duyệt, làm cho nó trở thành đối tác lý tưởng của bất kỳ công nghệ Server nào.
### 1.2. Tại sao cần tìm hiểu về AngularJS ?
Khởi nguồn từ sự phát triển mạnh mẽ của Javascript.

Với ý tưởng ban đầu là tạo ra một ngôn ngữ thông dịch tích hợp vào trình duyệt nhằm tăng tính tương tác của người dùng với trang web, với sự mềm dẻo của mình thì ngày nay Javascript đã làm được nhiều điều hơn thế. Và hiện tại , với sự ra đời của ECMAScript 5 và mới đây là ECMAScript 6 thì JS đã trở thành một ngôn ngữ toàn diện vô cùng mạnh mẽ và linh hoạt. Tiêu biểu là MEAN.JS - một giải pháp full-stack của JavaScript giúp chúng ta có thể xây dựng các ứng dụng web nhanh , mạnh mẽ sử dụng MongoDB, Express, AngularJS và Node.js.

Các đặc tính nổi bật của AngularJS:
* AngularJS là một Framwork phát triển dựa trên Javascript để tạo các ứng dụng web phong phú.
* AngularJS thường dùng để phát triển frontend (giao diện khách hàng) thông qua các API để gọi data, sử dụng mô hình MVC rất mạnh mẽ.
* Mã nguồn AngularJS tự động fix với các trình duyệt khác nhau nên bạn không cần phải lo vấn đề tương thích trình duyệt.
* Angular là mã nguồn mở, hoàn toàn miễn phí và được phát triển bởi hàng ngàn các lập trình viên trên thế giới..
AngularJS tương tự như Ajax, nó sử dụng cơ chế data binding, hoạt động theo mô hình MVC và sử dụng service để tương tác với dữ liệu từ server.

### 1.3. Đặc trưng ,ưu và nhược điểm của AngularJS

### 1.3.1. Đặc trưng của AngularJs
* Phát triển dự trên Javascript
* Tạo các ứng dụng client-side theo mô hình MVC.
* Khả năng tương thích cao, tự động xử lý mã javascript để phù hợp vứi mỗi trình duyệt.
* Mã nguồn mở, miễn phí hoàn toàn và được sủ dụng rộng rãi.

### 1.3.2. Ưu điểm

* Cung cấp khả năng tạo ra các Single Page Aplication dễ dàng.
* Cung cấp khả năng data binding tới HTML, khiến cho người dùng cảm giác linh hoạt, thân thiện.
* Dễ dàng Unit test
* Dễ dàng tái sử dụng component
* Giúp lập trình viên viết code ít hơn với nhiều chức năng hơn.
* Chạy được trên các loại trình duyệt, trên cả PC lẫn mobile.

###  1.3.3. Nhược điểm

* Không an toàn : được phát triển từ javascript cho nên ứng dụng được viết bởi AngularJS không an toàn. Nên có sự bảo mật và xác thực phía server sẽ giúp ứng dụng trở nên an toàn hơn.
* Nếu người sử dụng ứng dụng của vô hiệu hóa JavaScript thì sẽ chỉ nhìn thấy trang cơ bản.

### 1.4. Dowload và cài đặt
Trước khi cài đặt AngularJS máy tính bạn cần phải cài đặt [Node.js](https://nodejs.org/en/download/) và npm.

* Để download bạn lên trang chủ AngularJS bấm vào nút màu xanh để download file angulajs.min.js phiên bản mới nhất về (đây chính là bộ thư viện của AngularJS) và include vào phần header:

`<script src="/js/angularjs.min.js"></script>`

* Hoặc bạn cũng có thể copy CDN sau khi bấm vào download từ trang chủ và gọi:

`<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.15/angular.min.js"></script>`

## 2. Từ AngularJS từ 1.4 đến 2.0

Trước khi chúng ta bắt đầu nói chuyện về AngularJs 2.0 cũng như về tương lai của nó, chúng ta hãy nhìn lại các phiên bản của AngularJS. Trải qua các phiên bản từ 1.4, 1.5, 1.6 và hiện tại Google đã công bố Angular 2 bản beta.

AngularJS 1.4 là phiên bản tốt nhất của Angular Team và được Google khuyên dùng . Nó chứa đầy đủ các bản và lỗi, nâng cấp tính năng và cải tiến hiệu suất. Nếu bạn đang sử dụng Angular, bạn nên nâng cấp lên 1.4 còn nếu bạn đang bắt đầu một dự án mới với Angular, đây là phiên bản bạn sẽ muốn được sử dụng. Để tìm hiểu thêm về nó, mọi người có thể xem trên trang chủ của AngularJS. 

Hiện tại Angular 2 – framework của Google dùng để xây dựng các ứng dụng web và di động bằng HTML và JavaScript, hiện đã có phiên bản beta.

![](https://ngoduchai.gitbooks.io/angularjs-2-0/content/angularjs-20-7-638.jpg)

Tuy Angular 2 vẫn chú trọng đến xây dựng các ứng dụng web, nhưng Angular 2 hiện tại cũng cho phép các lập trình viên xây dựng các ứng dụng gốc đa nền tảng dành cho iOS và Android với sự hỗ trợ của NativeScript và React Native.

Bên cạnh đó, Google cũng chú trọng đến tốc độ. Theo Google, Angular 2 thực hiện render và cập nhật các trang nhanh hơn gấp 8 lần so với Angular 1.

## 3.Những thay đổi trong AngularJS 2.0
Qua việc giới thiệu ở trên, mọi người đã có cái nhìn tổng quan về AngularJS 2.0 và để có một cái nhìn cụ thể hơn về những đặc trưng của AngularJS 2.0 thì chúng ta sẽ đi sâu vào từng đặc trưng của nó ở chương này và cùng nhau tìm hiểu Angular đã thay đổi Web như thế nào?

### 3.1. AtScript
AtScript được đưa vào sử dụng trong Angular 2.0, AtScript được xử lí bởi trình biên dịch Traceur.Tuy nhiên bạn vẫn có thể sử dụng JavaScript / ES5 thay vì AtScript để viết các ứng dụng trong Angular 2.0

`import {Component} from 'angular';`
  
`import {Server} from './server';`

`@Component({selector: 'foo'})`

  `export class MyComponent {  `

    `constructor(server:Server) {`

       `this.server = server;`

    `}`

  `}`


### 3.2. Improved Dependency Injection (DI)
Thay vì việc có một injector duy nhât cho cả application thì giờ trong Angular 2, mỗi component sẽ có một injector riêng.

Dependency Injection trong Angular 2.0 được cải thiện khá nhiều, nó sẽ lưu lại các address của các issues,đồng thời thêm các chức năng bị thiếu như child injectors và lifetime/scope.
### 3.3. Child Injectors
A child injector kế thừa lại tất cả các services của cha mẹ của chính nó. Tùy theo từng yêu cầu mà các loại objects khác nhau có thể được gọi ra và tự động ghi đè lên các various scopes.
### 3.4. Dynamic Loading
Đây là feature được coi là bị thiếu trong phiên bản hiện tại của Angular. Nó được thay thể ở trong phiên bản Angular 2.0, cho phép các developers thêm mới các directives hoặc controllers
### 3.5. Directives 
Trong Angular 2.0 có 3 loại directives:

* Component Directives – directive này sẽ tạo ra các thành phần được tái sử dụng bằng cánh đóng gói các logic bên trong JavaScript, HTML hoặc CSS
* Decorator Directives – các directives sẽ được dùng để trang trí các elements (ví dụ dùng cho các tooltip, hoặc ẩn hiện các elements thông qua các ng-show/ng-hide).

`@DecoratorDirective({`

`selector:'[ng-show]',`

`bind: { 'ngShow': 'ngShow' },`

`observe: {'ngShow': 'ngShowChanged'}`

`})`

`export class NgShow { `
 
`constructor(element:Element) {`

    `this.element = element;`

`}`

`ngShowChanged(newValue){`

    `if(newValue){`

        `this.element.style.display = 'block';`

    `}else{`

        `this.element.style.display = 'none';`

    `}`
`}`

`}`


* Template Directives – directive sẽ tái sử dụng lại các HTML template. instantce của template sẽ được chèn vào DOM để có thể kiểm soát đươc toàn bộ các directive

`@TemplateDirective({`

`selector: '[ng-if]',`

`bind: {'ngIf': 'ngIf'},`

`observe: {'ngIf': 'ngIfChanged'}`

`})`

`export class NgIf {  `

`constructor(viewFactory:BoundViewFactory, viewPort:ViewPort) {`

    `this.viewFactory = viewFactory;`

    `this.viewPort = viewPort;`

    `this.view = null;`

`}`

`ngIfChanged(value) {`

    `if (!value && this.view) {`

        `this.view.remove();`

        `this.view = null;`

    `}`

    `if (value) {`

        `this.view = this.viewFactory.createView();`

        `this.view.appendTo(this.viewPort);`

    `}`
`}`

`}`


### 3.6. Routing Solution
Bao gồm các chức năng cơ bản :
* Simple JSON-based Route Config
* Optional Convention over Configuration
* Static, Parameterized and Splat Route Patterns
* URL Resolver
* Query String Support
* Use Push State or Hashchange
* Navigation Model (For Generating a Navigation UI)
* Document Title Updates
* 404 Route Handling
* Location Service
* History Manipulation

### 3.7. Screen Activator

Điều này sẽ cung cấp cho các nhà phát triển kiểm soát tốt hơn các vòng đời chuyển hướng, thông qua một tập hợp function can * callbacks:
* canActivate – Cho phép / Ngăn điều hướng đến các controller mới.
* activate – Trả lời chuyển hướng thành công với controller mới.
* canDeactivate – Cho phép / Ngăn chặn chuyển hướng đi từ controller cũ.
* deactivate – Trả lời chuyển hướng thành công với controller cũ.
* Các callbacks sẽ trả về giá trị Boolean và Promise sẽ dùng các giá trị trả về để điều hướng theo yêu cầu cụ thể.

### 3.8. Logging

Angular 2.0 có 1 services riêng gọi là diary.js ,là 1 chức năng riêng phục vụ cho việc ghi log lại những thao tác của bạn.

### 3.9. Scope

$scope sẽ bị xóa bỏ ở trong phiên bản Angular 2.0 nhằm ủng hộ việc sử dụng ES6. THêm vào đó cấu trúc của Angular 2.0 bạn có thể thấy tương tự giống với ReactJS, nhằm múc đích để kết hợp lại 2 ngôn ngữ này cho các developer dễ dàng thao tác với chúng.

## 4. Ví dụ tạo ứng dụng Angular 2 với TypeScript
Sau khi đã cài đặt các phần mềm yêu cầu : node.js, npm ,typescript...
Chúng ta cần tạo thư mục dự án mới.
Sau đó thêm mới file tsconfig.json. File này để thiết lập các cấu hình biên dịch TypeScript:

`{

  "compilerOptions": {

    "target": "es5",

    "module": "system",

    "moduleResolution": "node",

    "sourceMap": true,

    "emitDecoratorMetadata": true,

    "experimentalDecorators": true,

    "removeComments": false,

    "noImplicitAny": false

  },

  "exclude": [

    "node_modules",

    "typings/main",

    "typings/main.d.ts"

  ]

}
`

Tiếp tục thêm file typings.json vào thư mục của dự án. Bởi vì có rất nhiều thư viện JavaScript mở rộng trong môi trường JavaScript với các tính năng và cú pháp khiến TypeScript nhầm lẫn khi biên dịch. Do đó chúng ta cần định nghĩa rõ ràng chúng trong file này.

`{`

  `"ambientDependencies": {`

    `"es6-shim": "registry:dt/es6-shim#0.31.2+20160317120654",`

    `"jasmine": "registry:dt/jasmine#2.2.0+20160412134438"`
  `}`

`}`

Thêm file package.json vào thư mục dự án

`{`
  `"name": "angular2",`

  `"version": "1.0.0",`

  `"scripts": {`

    `"start": "tsc && concurrently \"npm run tsc:w\" \"npm run lite\" ",`

    `"lite": "lite-server",`

    `"postinstall": "typings install",`

    `"tsc": "tsc",`

    `"tsc:w": "tsc -w",`

    `"typings": "typings"`
  `},`

  `"license": "ISC",`

  `"dependencies": {`

    `"angular2": "2.0.0-beta.17",`

    `"systemjs": "0.19.26",`

    `"es6-shim": "^0.35.0",`

    `"reflect-metadata": "0.1.2",`

    `"rxjs": "5.0.0-beta.6",`

    `"zone.js": "0.6.12"`
  `},`

  `"devDependencies": {`

    `"concurrently": "^2.0.0",`

    `"lite-server": "^2.2.0",`

    `"typescript": "^1.8.10",`

    `"typings":"^0.8.1"`
  `}`

`}`

Sau đó tạo Component và main cho nó sử dụng bootstrap và chèn html, css để hiển thị.

Ví dụ với chương trình đầu tiên in ra dòng chữ "Helllo! Welcome to AngularJS 2.0" html sẽ như sau:

`<html>`

  `<head>`

    `<title>Angular 2</title>`

    `<meta name="viewport" content="width=device-width, initial-scale=1">    `

    `<link rel="stylesheet" href="styles.css">`

    `<!-- 1. Load thư viện -->`
    `<!-- IE required polyfills, in this exact order -->`
    `<script src="node_modules/es6-shim/es6-shim.min.js"></script>`
    `<script src="node_modules/systemjs/dist/system-polyfills.js"></script>`
    `<script src="node_modules/angular2/es6/dev/src/testing/shims_for_IE.js"></script>   `

    `<script src="node_modules/angular2/bundles/angular2-polyfills.js"></script>`
    `<script src="node_modules/systemjs/dist/system.src.js"></script>`
    `<script src="node_modules/rxjs/bundles/Rx.js"></script>`
    `<script src="node_modules/angular2/bundles/angular2.dev.js"></script>`

    `<!-- 2. Cấu hình SystemJS -->`
    `<script>`
      `System.config({`
        `packages: {        `
          `app: {`
            `format: 'register',`
            `defaultExtension: 'js'`
          `}`
        `}`
      `});`
      `System.import('app/main')`
            `.then(null, console.error.bind(console));`
    `</script>`
  `</head>`

  `<!-- 3. Hiển thị ứng dụng -->`

  `<body>`

    `<my-app>"Hello! Welcome to AngularJS 2.0"</my-app>`

  `</body>`

`</html>`

Trên đây là tổng quan về AngularJS 2.0.

Để tìm hiểu kỹ hơn về Angular 2 xem tại [đây](https://angular.io/docs/ts/latest/).

Xem slide online về AngularJS 2.0 tại [đây](https://sway.com/QfbcpMQzGjUw2HuZ?play).

***
Tài liệu tham khảo:

https://angular.io/docs/ts/latest/quickstart.html
***
