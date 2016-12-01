Giới thiệu về Angular 2
![](https://1.bp.blogspot.com/-ns1tQ1-Aw4E/VnZPOxT1x7I/AAAAAAAAMGI/0am16xApXRU/s1600/angularjs_logo.svg_-650x401.png)
## I. Mở đầu về Angular
###  AngulagJS là gì ?
Đây là một mã nguồn mở, 1 framework cho các ứng dụng web, được phát triển từ năm 2009, hiện tại được duy trì bởi google và đã ra mắt phiên bản 2.

Định nghĩa chính thức được đưa ra như sau :

_AngularJS là một framework có cấu trúc cho các ứng dụng web động. Nó cho phép bạn sử dụng HTML như là ngôn ngữ mẫu và cho phép bạn mở rộng cú pháp của HTML để diễn đạt các thành phần ứng dụng của bạn một cách rõ ràng và xúc tích. Hai tính năng cốt lõi: Data binding(liên kết dữ liệu) và Dependency injection giúp loại bỏ phần lớn code mà bạn thường phải viết. Nó xảy ra trong tất cả các trình duyệt, làm cho nó trở thành đối tác lý tưởng của bất kỳ công nghệ Server nào._

Để học được AngularJS bạn cần phải có những kiến thức cơ bản về JavaScript, biết cách xử lý object, string …. Việc bạn có hiểu biết chuyên sâu về JavaScript sẽ giúp cho bạn dễ dàng học AngularJS. Bản chất của AngularJS là hoạt động dạng Single Page, sử dụng API để lấy dữ liệu, vì vậy bạn cần biết các kĩ thuật DHTML, Ajax.

###  Đặc trưng của AngularJS

* Phát triển dự trên JavaScript
* Tạo các ứng dụng client-side theo mô hình MVC.
* Khả năng tương thích cao, tự động xử lý mã JavaScript để phù hợp vứi mỗi trình duyệt.
* Mã nguồn mở, miễn phí hoàn toàn và được sủ dụng rộng rãi.

### Các tính năng cơ bản :
* Scope (phạm vi) : là đối tượng có nhiệm vụ giao tiếp giữa controller và view của ứng dụng.
* Controller (điều khiển) : xử lí dữ liệu cho đối tượng $scope, từ đây bên views sẽ sử dụng các dữ liệu trong scope để hiển thị ra tương ứng.
* Data-binding (liên kết dữ liệu) : tự động đồng bộ dữ liệu giữa model và view.
* Service (dịch vụ) : là singleton object được khởi tạo 1 lần duy nhất cho mỗi ứng dụng, cung cấp các phương thức lưu trữ dữ liệu có sẵn ($http, $httpBackend, $sce, $controller, $document, $compile, $parse, $rootElement, $rootScope …..)
* Filter (bộ lọc) : lọc ra các thành phẩn của một mảng và trả về mảng mới.
* Directives : dùng để tạo các thẻ HTML riêng phục vụ những mục đích riêng. AngularJS có những directive có sẵn như ngBind, ngModel…
* Templates : một thành phần của view, hiển thị thông tin từ controller.
* Routing : chuyển đổi giữa các action trong controller, qua lại giữa các view.
* MVC & MVVM : mô hình thiết kế để phân chia các ứng dụng thành nhiều phần khác nhau (gọi là Model, View và Controller) mỗi phần có một nhiệm vụ nhất định. AngularJS không triển khai MVC theo cách truyền thống, mà gắn liền hơn với Model-View-ViewModel.
* Deep linking : Liên kết sâu, cho phép bạn mã hóa trạng thái của ứng dụng trong các URL để nó có thể đánh dấu với công cụ tìm kiếm. Các ứng dụng có thể được phục hồi lại từ các địa chỉ URL với cùng một trạng thái.
* Dependency Injection: AngularJS có sẵn một hệ thống con dependency injection để giúp các lập trình viên tạo ra các ứng dụng dễ phát triển, dễ hiểu và kiểm tra.

![](https://viblo.asia/uploads/images/ae335feaa22a947570f8d5bac3063dec9d3628b3/e273d6c56fa11345254de3175c262fb95e7e0471.png)
### Ưu điểm của AngularJS
* Cung cấp khả năng tạo ra các Single Page Aplication dễ dàng.
* Cung cấp khả năng kiên kết dữ liệu tới HTML, khiến cho người dùng cảm giác linh hoạt, thân thiện.
* Dễ dàng viết Unit test.
* Dễ dàng tái sử dụng component.
* Giúp lập trình viên viết code ít hơn với nhiều chức năng hơn.
* Chạy được trên các loại trình duyệt, trên cả PC lẫn mobile.

### Nhược điểm
* Không an toàn : được phát triển từ javascript cho nên ứng dụng được viết bởi AngularJS không an toàn. Nên có sự bảo mật và xác thực phía server sẽ giúp ứng dụng trở nên an toàn hơn.
* Phu thuộc : Nếu người sử dụng ứng dụng của vô hiệu hóa JavaScript thì sẽ chỉ nhìn thấy trang cơ bản.

## Những thay đổi chính trên Angular 2
* Component sẽ là một khái niệm trung tâm; nghe vài nhận định rằng web component là tương lai của web, và Angular 2 được xây dựng trước cho sự tương thích này.
* Với những người đã biết AngularJS thì nhiều khái niệm cũ như ng-app, scope, controller, jqLite sẽ không còn nữa.
* Xây dựng trên nền ES6, chuẩn công nghệ javascript mới nhất được thông qua, khiến javascript trở nên mạnh và quen thuộc hơn với nhiều lập trình viên với việc bổ sung class, kế thừa, hay hỗ trợ một số cấu trúc dữ liệu phổ biến như map, set.. ES6 vẫn còn là tương lai, do đó khi dùng ng2 bạn nên tìm hiểu về TypeScript . Hiện nhiều trình duyệt chưa hỗ trợ ES6 thì bạn đã có thể code theo chuẩn ES6 thoải mái trên Typescript và engine sẽ compile ra phiên bản tương thích như ES5  cho nhiều trình duyệt.
* Mobility: hỗ trợ mạnh hơn cho việc xây dựng các ứng dụng mobile. Xem video trên youtube thấy người của Ionic đứng cùng Angular giới thiệu về material design trong Angular cho thấy sự kết nối mobility của nó. Mình cũng rất quan tâm đến bộ 3 angular – ionic – phonegap trong xây dựng các ứng dụng hybrid trên mobile. Đó là một lý do chính mình muốn học angular.
* Nâng cao về hiệu năng: là một nhiệm vụ trọng tâm dẫn đến nhiều thay đổi như về cách liên kết dữ liệu, nghe nói hiệu năng tốt hơn 5- 10 lần. AngularJS sử dụng $watch nhiều quá do liên kết tự động 2 chiều, điều này đã được điều chỉnh trong Angular 2.
* Cải tiến về Dependency Injection, Modular, Data Binding... những chi tiết kĩ thuật này sẽ được bạn cảm nhận qua thực hành.
* Migration path với NG1: hiện cũng có chiến lược cho việc hỗ trợ cho các ứng dụng trên NG1 có thể chuyển đổi lên NG2, về cơ bản đó là việc xây dựng phiên bản trung gian cho phép chạy lẫn kiểu code của cả hai phiên bản.