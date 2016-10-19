# Mục lục
1. [Angular2 là gì](#whatisangular2)

2. [Các đặc tính của Angular2 ] (#feature)

3. [Các thành phần chính trong Angular2] (#achitect)

4. [Ngôn ngữ Typescript trên Angular2] (#typescript)

5. [Ứng dụng demo] (#demo)

6. [Tài liệu tham khảo](#document)

<a name="whatisangular2"/>
# 1. Angular 2 là gì
- một bộ Javascript Framework rất mạnh
- một Framework mã nguồn mở hoàn toàn miễn phí 
- thường được sử dụng để xây dựng project Single Page Application (SPA)
- Phiên bản mới nhất: 2.1, xem tại https://code.angularjs.org/

<a name="feature"/>
# 2. Các đặc tính của Angular 2 
## Cross Platform
Angular 2 đã trở thành platform, hỗ trợ đa nền tảng.
Với Angular2, bạn có thể 
- Xây dựng ứng dụng web hiện đại với hiệu năng cao, offline và không cần cài đặt.
- Xây dựng ứng dụng di động mobile app giống như Ionic Framework, NativeScript hay React Native
- Xây dựng ứng dụng cài đặt trên hệ điều hành Mac, Windows, Linux với những phương thức sử dụng dành cho ứng dụng web cùng với khả năng truy cập vào API gốc của hệ điều hành

##Tốc độ, hiệu năng và hiệu suất
- So sánh với với ứng dụng Angular 1, lần đầu render của Angular2 nhanh gấp 2.5 lần, re-rendering thay đổi thành gấp 4.2 lần. Và hiện nay phần view được render trước từ server-side, biên dịch offline và view caching giúp giao diện mượt hơn và tốc độ của Angular2 nhanh hơn gấp 5 lần so với AngularJS nhờ tính năng tuning Của JavaScript.
- Ngôn ngữ phù hợp với ngữ nghĩa, cú pháp viết dễ dàng. Giảm độ phức tạp cho code: cấu trúc mới đơn giản, dễ học, nhiều template mẫu.
- Đơn giản trong việc định tuyến các URL. Angular 2.0 hỗ trợ nav, animated hiệu ứng, và lazy loading cho trình duyệt di động. Nếu bạn đang sử dụng route ở phiên bản trước, bạn cũng có thể dễ dàng chuyển đổi sang angular 2.0.

##Hỗ trợ phát triển toàn diện
- Kiểm thử: trở nên dễ dàng hơn. Với Karma dành cho unit test, bạn có thể dễ dàng phát hiện lỗi mỗi lần bạn lưu lại sự thay đổi của source code. Và Protractor giúp các kịch bản kiểm thử chạy nhanh hơn và ổn định hơn
- Hiệu ứng chuyển động: 
* + cung cấp chức năng tạo ra hiệu ứng chuyển động phức tạp một cách dễ dàng thông qua API
* + Cho phép xử lý thay đổi hiệu ứng đáp ứng với những sự kiện mà người dùng tương tác
- Khả năng truy cập: 
nâng cao khả năng truy cập thông qua màn hình và các thiết bị hỗ trợ
- Hỗ trợ đa ngôn ngữ: dễ dàng đưa ứng dụng trở nên dễ tiếp cận thông qua trình đọc màn hình và các thiết bị trợ giúp bằng cách tự tạo ra các aria thích hợp.

<a name="achitect" />
# 3. Các thành phần chính trong Angular 2 
## Kiến trúc tổng quan
![angular2](https://angular.io/resources/images/devguide/architecture/overview2.png)
- Module là thành phần quan trọng giúp ứng dụng trở thành một khối liên kết
- Service cung cấp các dữ liệu cần thiết cho Component. 
- Component hiển thị các thuộc tính qua Template.
- Template hiển thị view cho người dùng, bắt các sự kiện của người dùng và trả về cho Component
- Directive giúp định nghĩa các thẻ html, giúp cho việc hiển thị template

##Module
 - Giúp tổ chức một ứng dụng thành các khối chức năng liên kết
 - Mỗi ứng dụng phải có ít nhất một module, thường tên là App Module

##Component: 
![component](https://angular.io/resources/images/devguide/architecture/component-tree.png)
- Là cách thức chính xây dựng và xác định thành phần trên trang
- Ứng dụng sẽ được cấu trúc như một cây Component
- Root Component là thành phần cao nhất chứa các thành phần còn lại

##Templates: 
 - giống như HTML + cú pháp của Angular’s Template
 - cho phép component render HTML trên trang web 

##Metadata: 
- là dạng siêu dữ liệu cho Angular biết cách để thực thi một class
- các  metadata decorators thường dùng là @Component, @Injectable, @Input và @Output...
+ `@Component`: lấy đối tượng cấu hình cần thiết với dữ liệu mà Angular cần để tạo và thể hiện component và phần view tương ứng
+ `@Input/@Output`: các Component sẽ giao tiếp với nhau thông qua input và output. Nếu chạy trên browser thì input, output chính là các yếu tố thuộc tính (properties) và sự kiện (events)

##Databinding: 
![databinding](https://angular.io/resources/images/devguide/architecture/component-databinding.png)
- Là cách thức tự đồng bộ hóa dữ liệu giữa template và component
- Component gửi các giá trị, truyền các thuộc tính cho DOM hiển thị
- DOM bắt các sự kiện của người dùng như click…. để gửi về cho Component thực hiện
- Two-way binding: giá trị từ Component được hiển thị trên DOM và khi người dùng tác động, thay đổi giá trị này trên DOM thì trong Component giá trị sẽ được cập nhật

##Directives: 
- Angular templates là dynamic. Khi Angular render ra templates, nó làm thay đổi các phần tử DOM qua sự hướng dẫn của directive
- Directive là một thành phần mở rộng HTML, hay nói cách khác là các thuộc tính (properties) của các thẻ HTML mà Angular định nghĩa thêm
- Có 2 kiểu directive: `structural`(cấu trúc) và `attribute` (thuộc tính).
+ `Structural directive`: làm thay đổi layout bằng cách thêm, sửa, xóa các phần tử DOM như `*ngFor`, `*ngIf`.
+ `Attribute directive`: làm thay đổi giao diện hoặc hành vi của một phần tử đã xuất hiện như `ngModel`, `ngSwitch`, `ngStyle`, `ngClass`.

##Services:
 - cung cấp các phương thức lưu trữ dữ liệu xuyên suốt vòng đời của ứng dụng 
 - cung cấp phương thức truy xuất dữ liệu một cách nhất quán

##Dependency injection:
![dependency](https://angular.io/resources/images/devguide/architecture/injector-injects.png)
- Là một mô hình thiết kế phần mềm mà trong đó các thành phần được đưa ra từ những phần phụ thuộc
- Angular2  sử dụng dependency injection để cung cấp services cho các components mới cần khởi tạo service. Ví dụ như trên hình, component `Hero` cần phải lấy dữ liệu từ `HeroService` để xử lý. Khi đó, trước khi khởi tạo component, mọi yêu cầu tới `HeroService` sẽ được resolve và trả về. Sau đó, Angular có thể gọi hàm khởi tạo với các service đóng vai trò như tham số.
- Angular2 tạo liên kết mạnh mẽ, dễ dàng sử dụng khai báo Injection

Chi tiết xem tại: https://angular.io/docs/ts/latest/guide/architecture.html#

<a name="typescript"/>
# 4. Ngôn ngữ TypeScript trên Angular2
## TypeScript là gì?
- ngôn ngữ lập trình open source được Microsoft nghiên cứu và phát triển, phiên bản đầu tiên được phát hành vào tháng 10-2012. 
- là tập cha của ECMAScript (tên gọi khác của JavaScript), nó hỗ trợ tất cả cú pháp cũng như câu lệnh Javascript, đồng thời phát triển thêm nhiều tính năng vượt trội.
![TypeScript](http://www.joshmorony.com/wp-content/uploads/2016/05/typescript-ts.png)

## TypeScript có gì nổi bật? 
- sử dụng cơ chế Compile-time type checking: Một trong những lỗi phổ biến khi làm việc với Javascript đó là sai tên thuộc tính hoặc method. Tuy nhiên chỉ khi chạy (run-time) thì chúng ta mới có thể phát hiện ra lỗi. Trong khi đó, trình biên dịch trong TypeScript sẽ kiểm soát những lỗi này bằng cách phân tích static code.TypeScript sẽ rà soát những thuộc tính của các đối tượng hiện có và nếu chúng sai type thì trình biên dịch này sẽ đưa ra cảnh báo compile-time error. Với cơ chế này, thay vì phải đợi ứng dụng chạy (run-time) mới bắn lỗi cảnh báo thì nay các lỗi hay cảnh báo sẽ được show ra trong quá trình biên dịch (compile-time)
- sử dụng các kiểu dữ liệu chặt chẽ mà vẫn tương thích với JavaScript cho phép kiểm soát việc sử dụng sai kiểu cho các thành phần khai báo
- cho phép xây dựng mô hình mã nguồn dựa trên mô hình hướng đối tượng (rất giống với mô hình OOP của C#, Java)
- tương thích với thư viện JavaScript sẵn có
- Có thể sử dụng TypeScript để phát triển ứng dụng cho backend (NodeJs) hay frontend với các ứng dụng chạy trên trình duyệt.
- cho phép phân tách thành các thành phần rời thông qua việc sử dụng module và namespace

### Tìm hiểu thêm về TypeScript
Chi tiết xem tại https://www.typescriptlang.org/docs/handbook/basic-types.html

<a name="demo" />
# 5. Ứng dụng Demo
- Slide thuyết trình: https://goo.gl/zLiRQj
- Source code và hướng dẫn chi tiết (README.md): https://github.com/truonganhhoang/int3507-2016/tree/master/xyz/helloworld

<a name="document" />
# 6. Tài liệu tham khảo 
- https://angular.io/features.html
- https://angular.io/docs/ts/latest/guide/architecture.html
- https://angular.io/docs/ts/latest/quickstart.html