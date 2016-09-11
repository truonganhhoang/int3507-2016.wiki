# Angular 2 là gì
- một bộ Javascript Framework rất mạnh
- một Framework mã nguồn mở hoàn toàn miễn phí 
- thường được sử dụng để xây dựng project Single Page Application (SPA)
- Phiên bản mới nhất: 2.0.0 beta 9, xem tại https://code.angularjs.org/

# Các tính năng mới của Angular 2 
## Phát triển các ứng dụng di động
Các thư viện module và định tuyến trong angular được nạp ưu tiên giúp ứng dụng của bạn được nạp đầy đủ các thư viện cần thiết, kể cả khi sử dụng các mạng có băng thông thấp cũng không cần phải chờ đợi lâu. Các tính năng đầu tiên trên di động bao gồm hỗ trợ cảm ứng, điều chỉnh hiệu suất và cách sử dụng tối thiểu bộ nhớ trên nền tảng di động, và các thành phần thiết kế giao diện người dùng thích nghi với nhiều thiết bị.

##Future Ready
Angular phiên bản 2.0 được viết trong nền tảng ES6 (ECMAScript 6), với việc bổ sung thêm các kiểu và chú thích. ES6 cho phép Angular được hưởng lợi từ các sản phẩm tốt nhất của JavaScript giúp mã viết ra dễ đọc và rõ ràng hơn.

##Phát triển linh hoạt hơn
Sự lựa chọn ngôn ngữ nào là tùy thuộc vào bạn. Ngoài việc cung cấp hỗ trỡ đầy đủ tính năng của ES6 và TypeScript, Angular 2.0 vẫn hoạt động tốt ngay cả trên các nền tảng ES5, Dart, CoffeScript, và các ngôn ngữ khác để biên dịch JavaScript. Như vậy đừng quá lo lắng về môi trường phát triển Angular 2.0.

##Tốc độ và hiệu năng
Tốc độ được cải thiện nhanh hơn gấp 5 lần, nhờ tính năng tuning Của JavaScript. Nếu bạn muốn đảm bảo tốc độ cho ứng dụng hiện tại của bạn thì Angular phiên bản 2.0 sẽ là lựa chọn tốt nhất.

##Đơn giản và dễ viết
Ngôn ngữ phù hợp với ngữ nghĩa, cú pháp viết dễ dàng. Giảm độ phức tạp cho nhóm của bạn: cấu trúc mới đơn giản, dễ học, nhiều template mẫu.

##Đơn giản việc định tuyến
Đơn giản trong việc định tuyến các URL. Angular 2.0 hỗ trợ nav, animated hiệu ứng, và lazy loading cho trình duyệt di động. Nếu bạn đang sử dụng route ở phiên bản trước, bạn cũng có thể dễ dàng chuyển đổi sang angular 2.0.

##Hiệu ứng animations
Hỗ trợ các hiệu animation trên thiết bị di động và ứng dụng desktop bằng cách sử dụng các event Angular. Bạn có thể sử dụng CSS, JavaScript và các dịch vụ cung cấp animate khi người dùng tương tác. Tính năng animations được sắp xếp trên một timeline.

##Injection
Angular 2.0 tạo liên hết mạnh mẽ, đơn giản để sử dụng khai báo injection. Khai báo injection giúp bạn viết kiểm thử dễ dàng hơn.

##Hỗ trợ các thành phần web
Cung cấp thêm các thành phần web, được xây dựng bằng cách sử dụng các thư viện khác, cho phép bạn truyền dữ liệu qua lại dễ dàng. Các thành phần Angular sử dụng các tiêu chuẩn web HTML 5 trong trình duyệt hỗ trợ.

##Hỗ trợ đa ngôn ngữ
Dễ dàng đưa ứng dụng trở nên dễ tiếp cận thông qua trình đọc màn hình và các thiết bị trợ giúp bằng cách tự tạo ra các thuộc aria thích hợp.
# Các thành phần chính trong Angular 2 
![angular2](https://angular.io/resources/images/devguide/architecture/overview2.png)
- **Module:** mỗi ứng dụng có ít nhất một module
- **Component:** dữ liệu trong các lớp component cho phép hiển thị với template (mẫu) hay được điều khiển cách hiển thị
- **Templates:** cho phép component render HTML trên trang web (cần khai báo các directives được sử dụng )
- **Metadata** cho Angular biết cách để thực thi một class
- **Data binding:** là cách thức tự đồng bộ hóa dữ liệu giữa template và component
- **Directives:** một thành phần mở rộng HTML, hay nói cách khác là các thuộc tính (properties) của các thẻ HTML mà Angular nó định nghĩa thêm
- **Services:**  khái niệm chỉ bất kỳ giá trị, chức năng, tính năng mà ứng dụng cần, một service thường là một class nhỏ, có mục đích rõ ràng
- **Dependency injection:** Thay vì việc có một injector duy nhất cho cả application thì giờ trong Angular 2, mỗi component sẽ có một injector riêng

Chi tiết xem tại: https://angular.io/docs/ts/latest/guide/architecture.html#

#Ngôn ngữ TypeScript trên Angular2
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


#Ứng dụng Demo
- Xem hướng dẫn tại đây: https://angular.io/docs/ts/latest/quickstart.html

#Tài liệu tham khảo 
- https://angular.io/