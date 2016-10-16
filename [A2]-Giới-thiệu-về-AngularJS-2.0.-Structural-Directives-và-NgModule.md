Giới thiệu về AngularJS 2.0
![](https://1.bp.blogspot.com/-ns1tQ1-Aw4E/VnZPOxT1x7I/AAAAAAAAMGI/0am16xApXRU/s1600/angularjs_logo.svg_-650x401.png)
## I. Mở đầu về AngularJs
###  AngulagJS là gì ?
Đây là một mã nguồn mở, 1 framework cho các ứng dụng web. Được phát triển từ năm 2009, hiện tại được duy trì bởi google và đã ra mắt phiên bản 2.0

Định nghĩa chính thức được đưa ra như sau :

_AngularJS là một framework có cấu trúc cho các ứng dụng web động. Nó cho phép bạn sử dụng HTML như là ngôn ngữ mẫu và cho phép bạn mở rộng cú pháp của HTML để diễn đạt các thành phần ứng dụng của bạn một cách rõ ràng và súc tích. Hai tính năng cốt lõi: Data binding và Dependency injection của AngularJS loại bỏ phần lớn code mà bạn thường phải viết. Nó xảy ra trong tất cả các trình duyệt, làm cho nó trở thành đối tác lý tưởng của bất kỳ công nghệ Server nào._

Để học được AngularJS bạn cần phải có những kiến thức cơ bản javascript, object, string …. Việc bạn có hiểu biết chuyên sâu về javascript sẽ giúp cho bạn dễ dàng học AngularJS. Bản chất của AngularJS là hoạt động dạng Single Page, sử dụng API để lấy data, cho nên bạn cần biết các kĩ thuật DHTML, AJAX.

###  Đặc trưng của AngularJS

* Phát triển dự trên Javascript
* Tạo các ứng dụng client-side theo mô hình MVC.
* Khả năng tương thích cao, tự động xử lý mã javascript để phù hợp vứi mỗi trình duyệt.
* Mã nguồn mở, miễn phí hoàn toàn và được sủ dụng rộng rãi.

### Các tính năng cơ bản :
* Scope : là đối tượng có nhiệm vụ giao tiếp giữa controller và view của ứng dụng.
* Controller : xử lí dữ liệu cho đối tượng $scope, từ đây bên views sẽ sử dụng các dữ liệu trong scope để hiển thị ra tương ứng.
* Data-binding : tự động đồng bộ dữ liệu giữa model và view
* Service : là singleton object được khởi tạo 1 lần duy nhất cho mỗi ứng dụng, cung cấp các phương thức lưu trữ dữ liệu có sãn. ($http, $httpBackend, $sce, $controller, $document, $compile, $parse, $rootElement, $rootScope …..)
* Filter : Lọc các tập con từ tập item trong các mảng và trả về các mảng mới.
* Directive : dùng để tạo các thẻ HTML riêng phục vụ những mục đích riêng. AngularJS có những directive có sẵn như ngBind, ngModel…
* Temple : một thành phần của view, hiển thị thông tin từ controller
* Routing : chuyển đổi giữa các action trong controller, qua lại giữa các view.
* MVC & MVVM : mô hình thiết kế để phân chia các ứng dụng thành nhiều phần khác nhau (gọi là Model, View và Controller) mỗi phần có một nhiệm vụ nhất định. AngularJS không triển khai MVC theo cách truyền thống, mà gắn liền hơn với Model-View-ViewModel.
* Deep link : Liên kết sâu, cho phép bạn mã hóa trạng thái của ứng dụng trong các URL để nó có thể bookmark với công cụ tìm kiếm. Các ứng dụng có thể được phục hồi lại từ các địa chỉ URL với cùng một trạng thái.
* Dependency Injection: AngularJS có sẵn một hệ thống con dependency injection để giúp các lập trình viên tạo ra các ứng dụng dễ phát triển, dễ hiểu và kiểm tra.

![](https://viblo.asia/uploads/images/ae335feaa22a947570f8d5bac3063dec9d3628b3/e273d6c56fa11345254de3175c262fb95e7e0471.png)
### Ưu điểm của angularJS
* Cung cấp khả năng tạo ra các Single Page Aplication dễ dàng.
* Cung cấp khả năng data binding tới HTML, khiến cho người dùng cảm giác linh hoạt, thân thiện.
* Dễ dàng Unit test
* Dễ dàng tái sử dụng component
* Giúp lập trình viên viết code ít hơn với nhiều chức năng hơn.
* Chạy được trên các loại trình duyệt, trên cả PC lẫn mobile.

### Nhược điểm
* Không an toàn : được phát triển từ javascript cho nên ứng dụng được viết bởi AngularJS không an toàn. Nên có sự bảo mật và xác thực phía server sẽ giúp ứng dụng trở nên an toàn hơn.
* Nếu người sử dụng ứng dụng của vô hiệu hóa JavaScript thì sẽ chỉ nhìn thấy trang cơ bản.

## Những thay đổi chính trên Angular 2.0
* Component sẽ là một khái niệm trung tâm; nghe vài nhận định rằng web component là  tương lai của web, và Angular 2 được xây dựng trước cho sự tương thích này.
* Với những người đã biết NG 1 thì nhiều khái niệm cũ như ng-app, scope, controller, jqLite sẽ không còn nữa.
* Xây dựng trên nền ES6, chuẩn công nghệ javascript mới nhất được thông qua, khiến javascript trở nên mạnh và quen thuộc hơn với nhiều lập trình viên với việc bổ xung class, kế thừa , hay hỗ trợ một số cấu trúc dữ liệu phổ biến như map, set.. ES6 vẫn còn là tương lai, do đó khi dùng ng2 bạn nên tìm hiểu về TypeScript . Hiện nhiều trình duyệt chưa hỗ trợ ES6 thì bạn đã có thể code theo chuẩn ES 6 thoải mái trên Typescript và engine sẽ compile ra phiên bản tương thích như ES5  cho nhiều trình duyệt.
* Mobility: hỗ trợ mạnh hơn cho việc xây dựng các ứng dụng mobile. Xem video trên youtube thấy người của Ionic đứng cùng Angular giới thiệu về material design trong angular js cho thấy sự kết nối mobility của nó. Mình cũng rất quan tâm đến bộ 3 angular – ionic – phonegap trong xây dựng các ứng dụng hybrid trên mobile. Đó là một lý do chính mình muốn học angular.
* Nâng cao về performance: là một nhiệm vụ trọng tâm dẫn đến nhiều thay đổi như về cách binding dữ liệu, nghe nói performance tốt hơn 5- 10 lần. NG1 $watch nhiều quá do binding tự động 2 chiều, điều này đã được điều chỉnh trong NG2.
* Cải tiến về DI, modular, testability, binding.. những chi tiết kĩ thuật này sẽ được bạn cảm nhận qua thực hành.
* Migration path với NG1: hiện cũng có chiến lược cho việc hỗ trợ cho các ứng dụng trên NG1 có thể chuyển đổi lên NG2, về cơ bản đó là việc xây dựng phiên bản trung gian cho phép chạy lẫn kiểu code của cả hai phiên bản.

# Giới thiệu Structural Directives trong Angular 2
Mục đích : structural directives thay đổi cách phân bổ của DOM bằng cách thêm, thay thế và xóa các phần tử. Có các dạng structural directives mà chúng ta hay gặp sau:
NgFor : chạy vòng lặp và hiện thị dữ liệu. Chúng ta thường dùng để hiện thỉ danh sách của 1 danh sách hay mảng .
NgIf : tùy vào điều kiện mà chúng ta thêm hay xóa bỏ các phần tử trong cây DOM.
NgSwitchCase : giống như NgIf nhưng sẽ dùng khi chúng ta có nhiều biểu thức cần so sánh.

Đây là ví dụ minh họa về NgIf:

`<div *ngIf="hero">{{hero}}</div>`
Trong biểu thức ngIf trên: chương trình sẽ kiểm tra giá trị của hero. Nếu nó không rỗng thì giá trị hero sẽ được hiển thị ra màn hình và ngược lại.

Một ví dụ trực quan:


![Test](https://angular.io/resources/images/devguide/structural-directives/heavy-loader-toggle.gif)

Dưới đây là ví dụ về NgFor

`<div *ngFor="let hero of heroes">{{hero}}</div>`

Với ví dụ về ngFor này: chương trình sẽ lần lượt in ra các phần tử của mảng hay danh sách heroes.

# Giới thiệu về NgModule trong Angular 2