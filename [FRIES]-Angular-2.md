#[Fries] Giới thiệu về Angular 2

##Mục lục
* [Giới thiệu](https://github.com/truonganhhoang/int3507-2016/wiki/%5BFRIES%5D-Angular-2/_edit#gi%E1%BB%9Bi-thi%E1%BB%87u)
* [Lịch sử phát triển](https://github.com/truonganhhoang/int3507-2016/wiki/%5BFRIES%5D-Angular-2/_edit#l%E1%BB%8Bch-s%E1%BB%AD-ph%C3%A1t-tri%E1%BB%83n)
* [Tại sao sử dụng Angular 2?](https://github.com/truonganhhoang/int3507-2016/wiki/%5BFRIES%5D-Angular-2/_edit#t%E1%BA%A1i-sao-s%E1%BB%AD-d%E1%BB%A5ng-angular-2)
* [Đặc điểm nổi bật](https://github.com/truonganhhoang/int3507-2016/wiki/%5BFRIES%5D-Angular-2/_edit#%C4%90%E1%BA%B7c-%C4%91i%E1%BB%83m-n%E1%BB%95i-b%E1%BA%ADt)
* [Ưu điểm](https://github.com/truonganhhoang/int3507-2016/wiki/%5BFRIES%5D-Angular-2/_edit#%C6%AFu-%C4%91i%E1%BB%83m)
* [Nhược điểm](https://github.com/truonganhhoang/int3507-2016/wiki/%5BFRIES%5D-Angular-2/_edit#nh%C6%B0%E1%BB%A3c-%C4%91i%E1%BB%83m)
* [Những thay đổi chính trong kiến trúc của Angular 2](https://github.com/truonganhhoang/int3507-2016/wiki/%5BFRIES%5D-Angular-2/_edit#nh%E1%BB%AFng-thay-%C4%91%E1%BB%95i-ch%C3%ADnh-trong-ki%E1%BA%BFn-tr%C3%BAc-c%E1%BB%A7a-angular-2)
* [Tài liệu tham khảo](https://github.com/truonganhhoang/int3507-2016/wiki/%5BFRIES%5D-Angular-2/_edit#t%C3%A0i-li%E1%BB%87u-tham-kh%E1%BA%A3o)

##Giới thiệu
Angular 2 là một  framework được dùng để xây dựng  client applications dựa trên HTML và JavaScript hoặc một ngôn ngữ (như Dart hoặc TypeScript) có thể dịch sang JavaScript [\[1\]](https://angular.io/docs/ts/latest/guide/architecture.html).

##Lịch sử phát triển
Bản beta của Angular 2 được đưa ra vào  tháng 3 năm 2014. Và chỉ cách đây vài ngày, ngày 15 tháng 9 năm 2016 bản chính thức đã được tung ra [\[2\]](https://github.com/angular/angular).

##Tại sao sử dụng Angular 2?
* Angular 2 đơn giản và ít khái niệm hơn nên  hơn Angular 1 nên sẽ dễ học hơn.
* Bạn có thể cập nhật một lượng lớn dữ liệu với lượng bộ nhớ tối thiểu.
* Angular 2 giúp tăng tốc độ tải ban đầu.

##Đặc điểm nổi bật
* Angular 2 nhanh hơn, dễ sử dụng hơn so với Angular 1
* Nó không chỉ hỗ trợ các phiên bản hiện tại của trình duyệt mà còn cả các phiên bản trước đó (bao gồm cả IE9+ và Android 4.1+)
* Angular 2 hỗ trợ mạnh mẽ cho việc xây dựng các ứng dụng mobile.
* Cấu trúc code đơn giản hơn Angularjs 1.

##Ưu điểm
* Nếu một ứng dụng cần tải một lượng lớn dữ liệu, thì Angular 2 vẫn giữ đầy đủ UI responsive.
* Angular 2 sử dụng server side rendering giúp tăng tốc độ view trên mobile
* Làm việc tốt với ECMAScript và những ngôn ngữ có thể compile sang JavaScript.
* Sử dụng dependency injection để bảo trì mà không cần viết quá nhiều dòng code.
* Mỗi thành phần đều được coi như là một Component.

##Nhược điểm
* Angular 2 mới ra, còn rất trẻ bởi vậy cộng đồng hỗ trợ chưa nhiều.

##Những thay đổi chính trong kiến trúc của Angular 2
![Architecture](https://angular.io/resources/images/devguide/architecture/overview2.png)

* **Component** sẽ là một khái niệm trung tâm; nghe vài nhận định rằng web component là  tương lai của web, và Angular 2 được xây dựng trước cho sự tương thích này. Component là sự kết hợp của Template và Controller trong Angular 1
* Với những người đã biết NG 1 thì nhiều khái niệm cũ như `ng-app`, `scope`, `controller`, `jqLite` sẽ không còn nữa.
* Xây dựng trên nền ES6, chuẩn công nghệ javascript mới nhất được thông qua, khiến javascript trở nên mạnh và quen thuộc hơn với nhiều lập trình viên với việc bổ xung class, kế thừa , hay hỗ trợ một số cấu trúc dữ liệu phổ biến như map, set.. ES6 vẫn còn là tương lai, do đó khi dùng ng2 bạn nên tìm hiểu vềTypeScript . Hiện nhiều trình duyệt chưa hỗ trợ ES6 thì bạn đã có thể code theo chuẩn ES 6 thoải mái trên Typescript và engine sẽ compile ra phiên bản tương thích như ES5  cho nhiều trình duyệt.
* Mobility: hỗ trợ mạnh hơn cho việc xây dựng các ứng dụng mobile. Xem video trên youtube thấy người của Ionic đứng cùng Angular giới thiệu về [material design](https://material.angularjs.org/latest/) trong angular js cho thấy sự kết nối mobility của nó. Mình cũng rất quan tâm đến bộ 3 angular – ionic – phonegap trong xây dựng các ứng dụng hybrid trên mobile. Đó là một lý do chính mình muốn học agular.
* Nâng cao về **performance**: là một nhiệm vụ trọng tâm dẫn đến nhiều thay đổi như về cách binding dữ liệu, nghe nói performance tốt hơn 5- 10 lần. NG1 $watch nhiều quá do binding tự động 2 chiều, điều này đã được điều chỉnh trog NG2.
* **Component** về DI, modular, testability, binding.. những chi tiết kĩ thuật này sẽ được bạn cảm nhận qua thự hành.
* **Migration** path với NG1: hiện cũng có chiến lược cho việc hỗ trợ cho các ứng dụng trên NG1 có thể chuyển đổi lên NG2, về cơ bản đó là việc xây dựng phiên bản trung gian cho phép chạy lẫn kiểu code của cả hai phiên bản.

##Tài liệu tham khảo

* [1] [https://angular.io/docs/ts/latest/guide/architecture.html](https://angular.io/docs/ts/latest/guide/architecture.html)
* [2] [https://github.com/angular/angular](https://github.com/angular/angular)
* [http://www.angular2.com](http://www.angular2.com)
* [https://angular.io/docs/ts/latest/quickstart.html](https://angular.io/docs/ts/latest/quickstart.html)
* [http://eisenbergeffect.bluespire.com/all-about-angular-2-0](http://eisenbergeffect.bluespire.com/all-about-angular-2-0)
* [https://material.angularjs.org/latest](https://material.angularjs.org/latest)
* [https://egghead.io/technologies/angular2](https://egghead.io/technologies/angular2)
* [https://github.com/mgechev/angular2-seed](https://github.com/mgechev/angular2-seed)
* [http://victorsavkin.com/post/118372404541/the-core-concepts-of-angular-2](http://victorsavkin.com/post/118372404541/the-core-concepts-of-angular-2)
* [http://angular-tips.com/blog/2015/06/why-will-angular-2-rock](http://angular-tips.com/blog/2015/06/why-will-angular-2-rock)