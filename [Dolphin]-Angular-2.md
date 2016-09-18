
![](https://www.devbattles.com/images/upload/sand/2015-08/1438677279.jpg)
#  A.Tổng quan về AngularJS

## 1. Angular JS là gì ?
 Angular là một bộ Javascript Framework rất mạnh và thường được sử dụng để xây dựng project Single Page Application (SPA). Nó hoạt động dựa trên các thuộc tính mở rộng HTML (các atributes theo quy tắc của Angular). Đây là một Framework mã nguồn mở hoàn toàn miễn phí và được hàng ngàn các lập trình viên trên thế giới ưa chuộng và sử dụng. Framework này được thế hệ Web 2.0 phát triển khá mạnh ở nước ngoài, tuy nhiên ở Việt Nam thì vẫn chưa thông dụng lắm.

## 2. Những ai cần nắm bắt AngularJS
 Về thành phần đối tượng học serie AngularJS căn bản đến nâng cao này là những bạn muốn đi theo nghề lập trình web nói chung và những bạn muốn sử dụng AngularJS để làm dự án nói riêng. Mình cam đoan rằng sau khi serie này hoàn thành bạn có thể tự mình làm ứng dụng Angular căn bản, hay thầm chí là ứng dụng Angular nâng cao nếu như bạn có tâm huyết tìm hiểu đến cùng.

Hy vọng rằng sau loạt serie này bạn sẽ tự mình nghiên cứu thêm nhé, vì bản chất học lập trình không thể nào trình bày full được mà chỉ ở mức basic, chỉ đường cho bạn đi thôi.

## 3. Bạn cần chuẩn bị những kiến thức gì để học AngularJS[sửa | sửa mã nguồn]
 Để học được Angular thì bạn phải có kiến thức cơ bản về javascript, biết cách xử lý object, string, … Hay thậm chí nếu như bạn biết chuyên sâu Javascript thì đó là một lợi thế rất nhiều. Vì bản chất Angular hoạt động dạng Single Page, sử dụng dạng API để lấy dữ liệu, vì vậy bạn phải biết các kỹ thuật xử lý DHTML, Ajax.

## 4. Các đặc tính của AngularJS
 AngularJS là một Framwork phát triển dựa trên Javascript để tạo các ứng dụng web phong phú
AngularJS thường dùng để phát triển frontend (giao diện khách hàng) thông qua các API để gọi data, sử dụng mô hình MVC rất mạnh mẽ
Mã nguồn AngularJS tự động fix với các trình duyệt khác nhau nên bạn không cần phải lo vấn đề tương thích trình duyệt
Angular là mã nguồn mở, hoàn toàn miễn phí và được phát triển bởi hàng ngàn các lập trình viên trên thế giới.
Chung quy lại có thể hiểu khi làm việc với AngularJS giống như là đang làm việc với Ajax, sử dụng cớ chế bind data, hoạt động theo mô hình MVC và sử dụng service để tương tác với dữ liệu từ server. Để rõ hơn thì chúng ta tìm hiểu các tính năng cố lõi của nó nhé.

## 5. Các tính năng code lõi của AngularJS
 Sau đây là các tính năng cố lõi quan trọng trong AngularJS

* Data-binding: (liên kết dữ liệu) tự động đồng bộ dữ liệu giữa model và view
* Scope: (Phạm vi) Đây là những đối tượng kết nối giữa Controller và View
* Controller: Đây là những hàm javascript xử lý kết hợp với bộ điều khiển Scope
* Service: Như tôi đề cập ở trên, AngularJS sử dụng các API được xây dựng từ các web service (PHP, ASP) để thao tác với DB.
* Filters: Bộ lọc lọc ra các thành phẩn của một mảng và trả về mảng mới
* Directives:  đánh dấu vào các yếu tố của DOM, nghĩa là sẽ tạo ra các thẻ HTML tùy chỉnh
* Templates: hiển thị thông tin từ controller, đây là một thành phần của views
* Routing:  chuyển đổi giữa các action trong controller
* MVC: Mô hình chia thành phần riêng biệt thành Model, View, Controller. Đây là một mô hình khá hay nhưng trong Angular thì nó được chế biến lại một chút gần giốn với MVVM (Model View View Model)
* Deep Linking: Liên kết sâu, cho phép bạn mã hóa trạng thái của ứng dụng  trong các URL  để nó có thể đánh dấu được với công cụ tìm kiếm.
* Dependency Injection: Angular giúp các nhà phát triển tạo ứng dụng  dễ dàng hơn để phát triển, hiểu và thử nghiệm dễ dàng.
Sau đây là hình ảnh mô hình cac thành phần quan trọng trong AngularJS:

Các thành phần của AngularJS
![](http://www.splessons.com/wp-content/uploads/2015/06/Angularjs-Overview-SPLessons.png)

## 6. Ưu điểm và nhược điểm của AngularJS
 Ưu điểm:

Angular cho phép tạo ra các ứng dụng một cách đơn giản, code sạch
Angular sử dụng data bind giống .NET với tính năng liên kết với HTML nên giúp người dùng cảm thấy dễ chịu.
Angular đang ở giai đoạn thử nghiệm
Angular có thể chạy trên hầu hết các trình duyệt điện thoại thông minh.
 Nhược điểm:

Mặc dù angular có nhiều lợi thế ưu điểm nhưng nó cũng có mặt trái ngược lại:

Không an toàn: Được phát triển từ javascript nên nó không an toàn, phía máy chủ phải thường xuyên xác nhận quyền để hệ thống chạy trơn tru.
Phụ thuộc: Nếu người dùng vô hiệu hóa javascript thì coi như đi tong con long bong.
## 7. Các Components chính trong AngularJS
Angular JS được chia làm ba thành phần chính sau đây:

* ng-app: định nghĩa này chỉ thị một kết nối ứng dụng Angular JS tới HTML
* ng-model: chỉ thị này liên kết với dữ liệu của ứng dụng Angular
* ng-bind: chỉ thị này dùng đưa dữ liệu vào HTML tags
.....


# B.Có gì mới trong AngularJS 2 ?

Nếu bạn đã trực tiếp làm các dự án trên AngularJS 1.0 thì chắc chắn bạn đã thấy rất nhiều kiến trúc, tư tưởng và các kỹ thuật được áp dụng, công việc phát triển ứng dụng trở nên nhẹ nhàng và dễ dàng hơn bao giờ hết! 

Mặc dù đã có rất nhiều thứ mới, hay ho trong AngularJS 1, nhưng vẫn chưa đủ! Thời đại của Web 2.0, thế hệ HTTP 2 đã ra đời, dường như những gì AngularJS 1 đem lại chưa đủ?

Bạn cần một Framework thực sự đầy đủ mà AngularJS đã làm được, nhưng còn về yếu tố mạnh mẽ đa nền tảng, đa thiết bị thì hẳn AngularJS 1 chưa làm được! Với lý do tương tác với DOM quá nhiều, kiến trúc và hiệu năng chưa thực sự tối ưu.

Vậy, AngularJS 2.0 đã làm được gì? Có gì mới trong phiên bản nâng cấp này ? Nó thực sự đủ hấp dẫn để chúng di chuyển sang, sẵn sàng đánh đổi để lấy trải nghiệm mới ?

Tư tưởng của Angular 2 đó là: 1 nền tảng cho cả Mobile và Desktop !

# C.Một số tính năng mới trong AngularJS 2.0

## 1. Tập trung vào Mobile
Đây là một hướng phát triển khá là táo bạo của AngularJS Team khi họ hướng đến bài toán thiết kế cho ứng dụng di động, giải quyết các vấn đề về thời gian tải, hiệu năng và các thách thức lớn trên nền tảng di dộng trước khi quay lại với Desktop và biến nó trở thành một bài toán đơn giản.

Hướng đến mobile, Angular Team thiết kế các thư viện và các routing đặc biệt cho mobile giúp lập trình viên có thể xây dựng các ứng dụng di dộng một cách lean – nghĩa là nhỏ gọn, tối ưu nên người sử dụng có lưu lượng băng thông thấp có thể sử dụng mà không cần chờ đợi.

## 2. Nhanh
AngularJS giờ đây cập nhật dựa trên các thay đổi dữ liệu, không phải DOM, để nhanh chóng cập nhật các bộ dữ liệu lớn với chi phí bộ nhớ là thấp nhất.

## 3. Linh động
Hỗ trợ viết ứng dụng với nhiều ngôn ngữ, bao gồm: JavaScript, TypeScript, và Dart. Các bạn có thể tùy biến ứng dụng của mình dựa vào sức mạnh tập thể của bạn.

## 4. Future Ready
Angular phiên bản 2.0 được viết trong nền tảng ES6 (ECMAScript 6), với việc bổ sung thêm các kiểu và chú thích. ES6 cho phép Angular được hưởng lợi từ các sản phẩm tốt nhất của JavaScript giúp mã viết ra dễ đọc và rõ ràng hơn.

## 5. Phát triển linh hoạt hơn
Sự lựa chọn ngôn ngữ nào là tùy thuộc vào bạn. Ngoài việc cung cấp hỗ trỡ đầy đủ tính năng của ES6 và TypeScript, Angular 2.0 vẫn hoạt động tốt ngay cả trên các nền tảng ES5, Dart, CoffeScript, và các ngôn ngữ khác để biên dịch JavaScript. Như vậy đừng quá lo lắng về môi trường phát triển Angular 2.0.

## 6. Đơn giản và dễ viết
Ngôn ngữ phù hợp với ngữ nghĩa, cú pháp viết dễ dàng. Giảm độ phức tạp cho nhóm của bạn: cấu trúc mới đơn giản, dễ học, nhiều template mẫu.

## 7. Đơn giản việc định tuyến
Đơn giản trong việc định tuyến các URL. Angular 2.0 hỗ trợ nav, animated hiệu ứng, và lazy loading cho trình duyệt di động. Nếu bạn đang sử dụng route ở phiên bản trước, bạn cũng có thể dễ dàng chuyển đổi sang angular 2.0.

## 8. Hiệu ứng ANIMATIONS
Hỗ trợ các hiệu animation trên thiết bị di động và ứng dụng destop bằng cách sử dụng các event Angular. Bạn có thể sử dụng CSS, JavaScript và các dịch vụ cung cấp animate khi người dùng tương tác. Tính năng animations được sắp xếp trên một timeline.

## 9. INJECTION
Angular 2.0 tạo liên hết mạnh mẽ, đơn giản để sử dụng khai báo injection. Khai báo injection giúp bạn viết kiểm thử dễ dàng hơn.

## 10. Hỗ trợ các thành phần web
Cung cấp thêm các thành phần web, được xây dựng bằng cách sử dụng các thư việc khác, cho phép bạn truyền dữ liệu qua lại dễ dàng. Các thành phần Angular sử dụng các tiêu chuẩn web HTML 5 trong trình duyệt hỗ trợ.

Bài viết trên tham khảo từ 1 số nguồn sau:

[Link 1 ](http://freetuts.net/tong-quan-ve-angularjs-200.html)
[Link 2](http://123blog.github.io/blog/2015/07/21/doi-net-ve-angular-2-dot-0/)
[Link 3](http://how.vndemy.com/js/angular2/1464-co-gi-moi-trong-angularjs-2/)
[Link 4](http://eisenbergeffect.bluespire.com/all-about-angular-2-0/)

Bạn muốn hiểu sâu hơn về AngularJS 2 có thể tham khảo link sau :

[Link 1](http://eisenbergeffect.bluespire.com/all-about-angular-2-0/)

nó sẽ cho bạn cái nhìn tương đối đầy đủ về AngularJS 2

Ngoài ra bạn còn có thể vào 2 trang này để tìm hiểu về AngularJS 2 nó hỗ trợ rất nhiều cho bạn , và giúp bạn có thể hiểu về bản chất của AngularJS 2 , cú pháp ,cách  viết … từ đó có thể tự làm một sản phẩm riêng cho mình :

[Link 1](http://www.angular2.com/)
[Link 2](https://angular.io/)

# D.Tổng quan về đề tài của nhóm:

Thông qua nghiên cứu về AngularJS 2 nhóm sẽ làm Component cho các loại câu hỏi trắc nghiệm để có thể demo những gì mình tự tìm hiểu được về AngularJS 2

Có trên:

[Link 1](http://demo.edustore.com.vn/)
[Link 2](http://www.ucan.vn/)

# E.Cách cài đặt Angular2 và Hello world ban đầu
Link hướng dẫn cài đặt và hello world ban đầu tại [đây](https://drive.google.com/file/d/0B4NElxA7qC4STENSc2d4ZmxDR1E/view)

# F.Ứng dụng Angluar2 component cho các loại câu hỏi trắc nghiệm
AngularJS  2 là một framework nguồn mở được phát triển từ năm 2009 bởi Misko Hevery and Adam Abrons có khá nhiều ưu điểm như :

+ code sạch ( dễ đọc hiểu , quản lý ), code khá ngắn gọn chú trọng tới phần thiết kế fontend

+ Tăng khả năng sử dụng lại các javascript component và thực thi Unit test dễ dàng.

+ Hỗ trợ trên tất cả các trình duyệt mobile

+..v..v

Nên AngularJS  sẽ là một trong những framework mà người lập trình sẽ chọn lựa cho các ứng dụng web

Components – Component là một khái niệm mới trong Angular 2, hầu hết tất cả mọi thứ đều quy về Component ngay cả bản thân ứng dụng cũng là một Component.

Inputs/Outputs – Các Component sẽ giao tiếp với nhau thông qua input và output. Nếu chạy trên browser thì input, output chính là các yếu tố thuộc tính (properties) và sự kiện (events).

Angluar2 component cho các loại câu hỏi trắc nghiệm hướng tới việc người lập trình sắp xếp và kết nối các component (với dữ liệu là các câu hỏi trắc nghiệm)  sao cho hệ thống đạt hiệu quả cao , với mỗi Input đầu vào của người dùng chọn sẽ có kết quả tương ứng

Một số ứng dụng của Angluar2 component cho các loại câu hỏi trắc nghiệm:

·       Phát triển website đề thi trắc nghiệm cho cấp độ tiểu học , trung học

·       Phát triển website ngân hàng đề thi trắc nghiệm đại học các môn toán,lý,hóa,sinh,anh,v..v

·       Phát triển website các dạng đề trắc nghiệm khi thi lấy bằng Tiếng Anh Ielts , Toiec , Thi đánh giá năng lực VSTEP (ĐHNN) , v..v

·       Phát triển website ngân hàng đề thi trắc nghiệm lấy bằng lái xe máy,ôtô:  A1,A2,B1,B2,C1 cũng những đề thi trắc nghiệm an toàn giao thông đường bộ,đường biển,đường hàng không .


# Slide online của nhóm tại [đây](https://sway.com/mlJJz860JoOlOFDJ)