# 1. Preparation
Các ứng dụng Angular 1 có cấu trúc khác biệt hoàn toàn so với ứng dụng Angular 2, có một ứng dụng Angular 1 không có nghĩa là có thể sử dụng những thành phần mới của Angular 2 vào một cách dễ dàng. Bởi vậy, Angular 2 đã cho ra đời "build-in tool" để di chuyển project sử dụng Angular 1 sang Angular 2

Một số ứng dụng có thể dễ dàng nâng cấp hơn, và có nhiều cách để giúp chúng ta thực hiện nó dễ dàng. Những bước đầu tiên trong việc chuẩn bị là cho mã tách biệt hơn, dễ bảo trì. Điều này không chỉ giúp việc nâng cấp dễ dàng hơn mà còn khiến ứng dụng Angular 1 tốt hơn.

Một trong những điều nâng cấp tốt là làm nó dần dần, chạy 2 framework cùng trong một ứng dụng, và nâng cấp từng Component một. Điều này khiến việc nâng cấp trở nên dễ dàng hơn với các ứng dụng lớn mà không gây gián đoạn việc kinh doanh, bởi vì việc nâng cấp toàn bộ sẽ tốn một khoảng thời gian tương đối.

##Chuẩn bị:

Có nhiều cách tổ chức một ứng dụng Angular 1. Khi chúng ta bắt đầu việc nâng cấp, một số thành phần có thể khó hơn một số còn lại. Có nhiều cách chúng ta có thể áp dụng và hãy lựa chọn trước khi thực hiện nó


###Đi theo hướng dẫn Angular

Có một số những luật riêng khiến việc nâng cấp trở nên dễ dàng hơn:
- Luật 1 là nên để một Component trong một file. Nó không chỉ giúp các Components dễ dàng "navigate" và tìm kiếm, mà còn cho phép ta di chuyển giữa 2 ngôn ngữ và framework một lần. Ví dụ: mỗi Controller, Component, Service và filter nên để riêng 1 file
- Luật 2: Những phần khác của ứng dụng nên để ở một thư mục khác và Angular modules


###Sử dụng Module Loader

Sử dụng một Module Loader như SystemJS, Webpack, Browerify cho phép chúng ta sẻ dụng những module hệ thống của TypeScript hoặc ES6 trong ứng dụng.

Khi chúng ta đưa ứng dụng vào sử dụng, Module Loader giúp việc đóng gói dễ dàng hơn thành các gói với các tùy chỉnh


##Di chuyển sang TypeScript

Nếu ta quyết định sử dụng TypeScript để viết Angular 2, chúng ta phải đưa trình biên dịch TypeScript chạy đúng như ta mong muốn
Một số bước sau:
- Với ứng dụng sử dụng Module Loader, TypeScript imports và exports có thể sử dụng trong các modules
- Thêm Type annotations và các hàm và biến để dễ dàng cho việc sửa lỗi
- Sử dụng các tính năng mới của ES6 như Arrow function, let, const cho mã dễ hiểu hơn, chuẩn hơn
- Services và Controllers có thể phân thành các classes


###Sử dụng Component Directives

Trong Angular 2, Components là thành phần chính giao diện người dùng được xây dựng nên. Chúng ta định nghĩa những phần của UI thành các Components.

Để tương thích với Angular 2, một thành phần Angular 1 có thể cấu hình những thuộc tính sau;
- restrict: Components dùng như những elements
- scope: Trong Angular 2, Components luông được bọc trong scope
- bindToController: Component nên được bọc trong controller thay vì $scope
- controller và controllerAs: Components có riêng Controller của nó
- template hoặc templateUrl: Components có riêng template của nó

Component directives có thể không sử dụng những thuộc tính sau:
- compile: Angular 2 không hỗ trợ
- replace: true: Angular 2 không thay thế một component element bằng một component template. Thuộc tính này cũng bị bỏ ở Angular 1
- priority và terminal: Trong khi Angular 1 component vẫn có thể sử dụng, Angular 2 không còn sử dụng nữa

Một component Angular 1 directive chuyển sang Angular 2 có thể giống như:
```
export function heroDetailDirective() {
  return {
    restrict: 'E',
    scope: {},
    bindToController: {
      hero: '=',
      deleted: '&'
    },
    template: `
      <h2>{{ctrl.hero.name}} details!</h2>
      <div><label>id: </label>{{ctrl.hero.id}}</div>
      <button ng-click="ctrl.onDelete()">Delete</button>
    `,
    controller: function() {
      this.onDelete = () => {
        this.deleted({hero: this.hero});
      };
    },
    controllerAs: 'ctrl'
  };
}
```
Component directive trên có thể viết lại sử dụng component API:
```
export const heroDetail = {
  bindings: {
    hero: '<',
    deleted: '&'
  },
  template: `
    <h2>{{$ctrl.hero.name}} details!</h2>
    <div><label>id: </label>{{$ctrl.hero.id}}</div>
    <button ng-click="$ctrl.onDelete()">Delete</button>
  `,
  controller: function() {
    this.onDelete = () => {
      this.deleted(this.hero);
    };
  }
};
```
Controller lifecycle hook như $onInit(), $onDestroy(), $onChanges() được giới thiệu ở Angular 1.5. Nó có nét tương đồng với Angular 2, do đó việc tổ chức lại sẽ giảm bớt trong quá trình nâng cấp lên Angular 2


# 2. Upgrading with The Upgrade Adapter

Module `upgrade` trong Angular 2 là tool rất hữu dụng cho việc nâng cấp mọi thứ nhỏ nhất trong ứng dụng. Với nó, chúng ta có thể kết hợp các Component của Angular 1 và 2 trong cùng một ứng dụng mà vẫn có thể hoạt động trơn tru. Như vậy, chúng ta không cần phải nâng cấp toàn bộ ứng dụng trong một lần, giai đoạn chuyển đổi này, Angular 1 và 2 vẫn chạy cùng nhau dễ dàng.

## 2.1. How the Upgrade Adapter works

Các tool chính được cung cấp bởi module `upgrade` gọi là `UpgradeAdapter`. Đây là một `service` có thể tự bật và quản lý các ứng dụng hybrid hỗ trợ trên cả Angular 1 và 2
Khi chúng ta sử dụng `UpgradeAdapter`, mỗi phiên bản của Angular đều chạy song song cùng một lúc. Những thứ có thể giúp cho các component và service ở hai phiên bản hoạt động được với nhau đó là: Dependency injection, DOM và Change dectection.

### 2.1.1. Dependency injection
Dependency injection nằm ở trước và trung tâm của cả Angular 1 và 2, nhưng ngoài ra vẫn có một vài điểm khác nhau về cách thức hoạt động giữa hai frameworks này.

Angular 1 | Angular 2
--- | --- 
Token luôn là kiểu string | Token có thể khác kiểu. Chúng thường là class, và có thể là string
Chỉ có chính xác một injection. Ngay cả trong ứng dụng có nhiều module thì tất cả mọi thứ đểu đổ vào một namespace | Hệ thống các injection được phân cấp theo cây, trong đó có một injection gốc, mỗi component sẽ được bổ sung thêm một injection con.

Dù khác biệt nhưng `UpgradeAdapter` vẫn giải quyết được:

* Chúng ta có thể tạo ra cho Angular 1 một service có sẵn để injection tới Angular 2 bằng cách *upgrading* chúng. Hai frameworks chia sẻ với nhau qua các singleton instance giống nhau của mỗi service. Trong Angular 2, các service luôn ở trong injection gốc và có sẵn trong mọi component. Chúng ta sẽ luôn có chuỗi token giống với token mà ta có ở trong Angular 1

* Chúng ta cũng có thể tạo service có sẵn của Angular 2 injection tới Angular 1 bằng cách *downgrading* chúng. Chỉ có injection gốc trong Angular 2 là có thể downgrade. Một lần nữa, các singleton instance là được chia sẻ giữa hai frameworks. Khi chúng ta đăng kí một downgrade, chúng ta cần xác định rõ ràng chuỗi token mà ta muốn sử dụng trong Angular 1.

![alt text](https://angular.io/resources/images/devguide/upgrade/injectors.png "injectors")

### 2.1.2. Component và DOM

Những gì chúng ta thấy trong DOM của một ứng dụng hybrid là các Components và Directives của cả hai frameworks. Các component giao tiếp với nhau bằng cách sử dụng các ràng buộc input và output binding được nối với nhau bởi `UpgradeAdapter`. Chúng có thể giao tiếp thông qua chia sẻ dependency injection.

Có hai điều quan trọng để hiểu về những gì xảy ra trong DOM của một ứng dụng hybrid:
* Mọi phần tử trong DOM được sở hữu bởi chỉ một trong hai frameworks, frameworks còn lại sẽ bỏ qua nó.
* Gốc của ứng dụng luôn là một template của Angular 1.

Do đó, một ứng dụng hybrid bắt đầu chạy như một ứng dụng Angular 1. Còn các view của component sẽ được quản lý bởi Angular 2, và nó có thể sử dụng bất kỳ component và directive của Angular 2.

Ngoài ra, chúng ta có thể xen vào giữa hai frameworks nếu cần, vượt qua ranh giới của chúng bằng một trong hai cách:
* Sử dụng một component từ frameworks khác.
* Nhúng hoặc tạo(protecting) nội dung từ frameworks khác.

![alt text](https://angular.io/resources/images/devguide/upgrade/dom.png "DOM")


### 2.1.3. Change dectection

Change dectection trong Angular 1 là tất cả về `scope.$apply()`. Sau mỗi sự kiện được xảy ra, `scope.$apply()` được gọi.

Trong Angular 2 lại khác. Trong khi change dectection vẫn xảy ra sau mỗi sự kiện, không cần gọi lại `scope.$apply()` khi nó xảy ra nữa.

Trong ứng dụng hybrid, `UpgradeAdapter` kết nối Angular 1 và 2:
* Mọi thứ trong ứng dụng chạy phía trong Angular 2 zone, mặc cho sự kiện có được xuất phát từ Angular 1 hay 2.
* `UpgradeAdapter` sẽ gọi Angular 1 `$rootScope.$apply()` sau mỗi lần đi về Angular zone. Từ đó tạo nên trigger cho chang dectection của Angular 1 sau mỗi sự kiện xảy ra.
 
![alt text](https://angular.io/resources/images/devguide/upgrade/change_detection.png "DOM")

## 2.2. Using the Upgrade Adapter with Angular 2 NgModules

Cả Angular 1 và 2 đều có những khái niệm riêng về các module để tổ chức một ứng dụng thành khối gắn kết.

Đi vào chi tiết, chúng khác nhau ở kiến trúc và cách thực hiện. Trong Angular 1, bạn thêm asset vào property của `angular.module`. Trong Angular 2, bạn tạo một hoặc nhiều class được trang trí với một decorator trong `NgModule` miêu tả asset trong metadata.

Trong một ứng dụng hybrid, chúng ta chạy song song cả hai phiên bản Angular. Có nghĩa là ta cần ít nhất một module trong mỗi frameworks. Chúng ta sẽ gửi module Angular 2 tới `UpgradeAdapter` trong khi sử dụng module Angular 1 cho việc tự khởi động.

## 2.3. Bootstrapping Hybrid Angular 1+2 Applications

Đây là bước đầu tiên để nâng cấp ứng dụng sử dụng `UpgradeAdapter`.

Ứng dụng thuần Angular 1 có thể tự khởi động bằng hai cách: Sử dụng directive `ng-app` trong HTML, hoặc gọi *angular.bootstrap* trong JavaScript. Trong Angular 2, chỉ có cách thứ hai là khả thi, không có `ng-app`. Đây là trường hợp của các ứng dụng hybrid. Do đó, nó là bước chuẩn bị tốt cho việc chuyển đổi từng bước cho ứng dụng Angular 1 sử dụng phương thức của JavaScript bootstrap ngay cả trước khi chuyển sang chế độ hybrid.

Chúng ta có một driven bootstrap `ng-app` như sau:
```html
<!DOCTYPE HTML>
<html>
  <head>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.5.3/angular.js"></script>
    <script src="app/1-ng-app/app.module.js"></script>
  </head>
  <body ng-app="heroApp" ng-strict-di>
    <div id="message" ng-controller="MainCtrl as mainCtrl">
      {{ mainCtrl.message }}
    </div>
  </body>
</html>
```

Chúng ta có thể xóa directive `ng-app` và `ng-strict-di` trong HTML và thay thế nó bằng cách gọi `angular.bootstrap` trong JavaScript, như sau:

```html
angular.bootstrap(document.body, ['heroApp'], {strictDi: true});
```

Tiếp theo, tạo một file `app.module.ts` và thêm nó vào class `NgModule`

```html
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
@NgModule({
  imports: [ BrowserModule ]
})
export class AppModule {}
```

Import và instantiate `UpgradeAdapter` với `AppModule` và gọi phương thức `bootstrap`. Phương thức này giống với `angular.bootstrap`:

```html
import { UpgradeAdapter } from '@angular/upgrade';
/* . . . */
const upgradeAdapter = new UpgradeAdapter(AppModule);
upgradeAdapter.bootstrap(document.body, ['heroApp'], {strictDi: true});
```

Chúc mừng, bạn đang chạy một ứng dụng hybrid của Angular 1 + 2. Code của Angular 1 vẫn làm việc như trước khi bạn chạy code của Angular 2.

```html
Chú ý, không giống `angular.bootstrap`, `upgradeAdapter.bootstrap` chạy bất đồng bộ.
Ứng dụng không được bật lên ngay lập tức. 
```

Khi chúng ta bắt đầu migrate các component sang Angular 2, chúng ta sẽ sử dụng `UpgradeAdapter` nhiều hơn là chỉ khởi tạo. Nó quan trọng để sử dụng các ví dụ tương tự của adapter across trên toàn bộ ứng dụng, vì nó lưu thông tin nội bộ về những gì đang xảy ra trong đó. Sẽ rất hữu ích để có một module cho việc chia sẻ `UpgradeAdapter` trong project:

```html
import { UpgradeAdapter } from '@angular/upgrade';
export const upgradeAdapter = new UpgradeAdapter(AppModule);
```

Ví dụ chia sẻ này có thể pull vào tất cả các module nào cần nó:

```html
import { upgradeAdapter } from './upgrade_adapter';
/* . . . */
upgradeAdapter.bootstrap(document.body, ['heroApp'], {strictDi: true});
```

## 2.4. Using Angular 2 Components from Angular 1 Code

Một khi chạy ứng dụng hybrid, chúng ta có thể bắt đầu quá trình nâng cấp code dần dần. Một trong những mô hình phổ biến cho công việc này là sử dụng một component của Angular 2 trong context của Angular 1. Từ đó ta sẽ có một component mới hoặc component của Angular 1 đã được viết lại bởi Angular 2.

Một component đơn giản của Angular 2 hiển thị thông tin của Hero:

```html
import { Component } from '@angular/core';
@Component({
  selector: 'hero-detail',
  template: `
    <h2>Windstorm details!</h2>
    <div><label>id: </label>1</div>
  `
})
export class HeroDetailComponent {
}
```

Nếu muốn sử dụng component này của Angular 1, chúng ta cần `downgrade` nó sử dụng UpgradeAdapter. Ta thực hiện trên *directive* của Angular 1, có thể đăng kí tring module Angular 1:

```html
import { HeroDetailComponent } from './hero-detail.component';
/* . . . */
angular.module('heroApp', [])
  .directive('heroDetail', upgradeAdapter.downgradeNg2Component(HeroDetailComponent));
```

Bởi vì `HeroDetailComponent` là một component của Angular 2, chúng ta cũng phải thêm nó vào `declarations` trong `AppModule`.

```html
import { HeroDetailComponent } from './hero-detail.component';
@NgModule({
  imports: [ BrowserModule ],
  declarations: [ HeroDetailComponent ]
})
export class AppModule {}
```

> Tất cả component của Angular 2, directive và pipe phải được khai báo trong NgModule.

Hầu hết các component không phải đơn giản. Trong đó có nhiều *input* và *output* kết nối chúng từ bên ngoài. Một component cho HeroDetail của Angular 2 có các input và output như sau:

```html
import { Component, EventEmitter, Input, Output } from '@angular/core';
import { Hero } from '../hero';
@Component({
  selector: 'hero-detail',
  template: `
    <h2>{{hero.name}} details!</h2>
    <div><label>id: </label>{{hero.id}}</div>
    <button (click)="onDelete()">Delete</button>
  `
})
export class HeroDetailComponent {
  @Input() hero: Hero;
  @Output() deleted = new EventEmitter<Hero>();
  onDelete() {
    this.deleted.emit(this.hero);
  }
}
```

Những input và output có thể cung cấp từ template của Angular 1, và `UpgradeAdapter` làm nhiệm vụ kết nối chúng:

```html
<div ng-controller="MainController as mainCtrl">
  <hero-detail [hero]="mainCtrl.hero"
               (deleted)="mainCtrl.onDelete($event)">
  </hero-detail>
</div>
```

Lưu ý rằng mặc dù ta đang ở trong template của Angular 1, **Chúng ta vẫn sử dụng các cú pháp attribute của Angular 2 để bind các input và output**. Đó là yêu cầu cho việc downgrade các component. 

```html
Trong Angular 2, ta nên cú pháp sử dụng nên là:
[myHero]="hero"
Trong khi đó, khi sử dụng cú pháp trong template của Angular 1, ta nên dùng:
[my-hero]="hero"
```

Do vẫn ở trong template của Angular 1, chúng ta vẫn sử dụng các directive khác của Angular 1 trên element, Angular 2 binding các thuộc tính vào nó. Ví dụ, ta có thể dễ dàng tạo nhiều bản sao của component sử dụng `ng-repeat`:

```html
<div ng-controller="MainController as mainCtrl">
  <hero-detail [hero]="hero"
               (deleted)="mainCtrl.onDelete($event)"
               ng-repeat="hero in mainCtrl.heroes">
  </hero-detail>
</div>
```

## 2.5. Using Angular 1 Component Directives from Angular 2 Code

(to be continue)


#3. PhoneCat Upgrade Tutorial

Trong phần này chúng ta sẽ xem một ví dụ hoàn thiện về nâng cấp ứng dụng sử dụng upgrade module. Chúng ta sẽ làm việc trên Angular PhoneCat từ nguyên gốc Angular 1 tutorial.

Trong suốt tiến trình chúng ta sẽ học cách áp dụng từng bước một dựa trên Preparation guide. 

Clone kho angular-phonecat
<screenshot_1>

- Mỗi component, service và filter đều chứa source file.
- core, phone-detail và phone-list modules đều chứa subdirectory. Những subdirectory này bao gồm JavaScript code.
- Unit tests đặt cạnh application code nơi chúng dễ dàng được tìm thấy.

##3.1. Switching to TypeScript

Chúng ta sẽ bắt đầu cài đặt TypeScript project:
```html
npm i typescript typings --save-dev
```
Thêm run scripts cho tsc trình dịch TypeScript và typings tool và package.json:
```html
{
	"scripts": {
		"tsc": "tsc",
		"tsc:w": "tsc -w"
	}
}
```
Bây h chúng ta có thể sử dụng Typings để cài đặt định nghĩa cho các thư viện có sẵn:
```html
npm run typings install dt~jquery dt~angular dt~angular-route \
dt~angular-resource dt~angular-mocks dt~angular-animate \
dt~jasmine -- --save --global
```
Nó sẽ thêm typings vào typings.json file

Chúng ta thêm tsconfig.json file vào project directory. tsconfig.json:
```html
{
	"compilerOptions": {
		"target": "es5",
		"module": "commonjs",
		"moduleResolution": "node",
		"sourceMap": true,
		"emitDecoratorMetadata": true,
		"experimentalDecorators": true,
		"removeComments": false,
		"noImplicitAny": false,
		"suppressImplicitAnyIndexErrors": true
	}
}
```
Chạy TypeScript compiler từ commnand line:
```html
npm rung tsc:w
```
Thêm type annotations 
app/core/checkmark/checkmark.filter.ts
```html	
angular.
module('core').
filter('checkmark', function() {
	return function(input: boolean) {
		return input ? '\u2713' : '\u2718';
	};
});
```
Trong Phone service chúng ta có thể chú thích rõ ràng $resource service dependency
app/core/phone/phone.service.ts :
```html
angular.
  module('core.phone').
  factory('Phone', ['$resource',
    function($resource: angular.resource.IResourceService) {
      return $resource('phones/:phoneId.json', {}, {
        query: {
          method: 'GET',
          params: {phoneId: 'phones'},
          isArray: true
        }
      });
    }
  ]);

```
File app.config.ts : 
```html 
angular.
  module('phonecatApp').
  config(['$locationProvider', '$routeProvider',
    function config($locationProvider: angular.ILocationProvider,
                    $routeProvider: angular.route.IRouteProvider) {
      $locationProvider.hashPrefix('!');
      $routeProvider.
        when('/phones', {
          template: '<phone-list></phone-list>'
        }).
        when('/phones/:phoneId', {
          template: '<phone-detail></phone-detail>'
        }).
        otherwise('/phones');
    }
  ]);

```
New class cho phone list component controller: 
app/phone-list/phone-list.component.ts: 
```html 
class PhoneListController {
  phones: any[];
  orderProp: string;
  query: string;
  static $inject = ['Phone'];
  constructor(Phone: any) {
    this.phones = Phone.query();
    this.orderProp = 'age';
  }
}
angular.
  module('phoneList').
  component('phoneList', {
    templateUrl: 'phone-list/phone-list.template.html',
    controller: PhoneListController
  });
```
Trong Phone detail controller t có 2 thành phần: 1 cho the phone mà người dùng nhìn vào và thành phần còn lại cho URL của curently displayed image. 
```html
 class PhoneDetailController {
  phone: any;
  mainImageUrl: string;
  static $inject = ['$routeParams', 'Phone'];
  constructor($routeParams: angular.route.IRouteParamsService, Phone: any) {
    let phoneId = $routeParams['phoneId'];
    this.phone = Phone.get({phoneId}, (phone: any) => {
      this.setImage(phone.images[0]);
    });
  }
  setImage(imageUrl: string) {
    this.mainImageUrl = imageUrl;
  }
}
angular.
  module('phoneDetail').
  component('phoneDetail', {
    templateUrl: 'phone-detail/phone-detail.template.html',
    controller: PhoneDetailController
  });
```
##3.2 Cài đặt Angular 2
Cài đặt Angular 2 vào project với SystemJs module loader. (Quickstart)
- Thêm Angular 2 và các dependencies mới vào package.json
- Thêm new typings và typings.json
- Thêm SystemJs configuration file systemjs.config.js vào thư mục root.
Sau đó chạy:
```html 
npm install
npm run typings install
```

Chuyển file app/index.html đến thư mục root. Sau đó thay đổi server root path trong package.json: 
```html 
{
  "scripts": {
    "start": "http-server -a localhost -p 8000 -c-1 ./"
  }
}
```