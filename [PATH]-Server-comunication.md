# Tìm hiểu về RxJS library  
## I.	RxJS là gì ?   
RX (Reactive Extensions) là một project C# do microsoft phát triển còn RxJS là version JS tương ứng. Cho đến thời điểm hiện tại thì có rất nhiều version cho các ngôn ngữ khác như Java, JavaScript, Scala, C++, Ruby, Python, Groovy, JRuby, Kotlin.
## II.	Enable RxJS operators.  
* Thư viện RxJS rất rộng, nó bao gồm nhiều thư viện con khác. Nói đến đây chúng ta có thể hình dung về vấn đề dung lượng khi mà chúng ta build một ứng dụng và deploy nó vào thiết bị di động. Do vậy chúng ta chỉ nên add một vài thư viện mà chúng ta thực sự cảm thất cần thiết.
* Theo đó, angular cung cấp các version nhỏ hơn của Observable trong rxjs/Observable module.
* Cú pháp để import các thư viện nhỏ đó vào được đặt trong file app/rxjs-operators.ts.  

![1](https://github.com/truonganhhoang/int3507-2016/blob/master/PATH/images/Server%20comunication/1.png)  
Và sau đó chúng ta import rxjs/operators vào app.component.ts.  
![2](https://github.com/truonganhhoang/int3507-2016/blob/master/PATH/images/Server%20comunication/2.png)  
## III.   RxJS observable of HTTP response.  
Phương thức http.get sẽ trả về một Observable của giao thức HTTP response, có trong thư viện  Rxjs.  
## IV.	 Extract Json data.
Cú pháp như ví dụ sau :  
![3](https://github.com/truonganhhoang/int3507-2016/blob/master/PATH/images/Server%20comunication/3.png)  
Đối tượng response trả về không giữ dữ liệu của chúng ta ở một cái form mà chúng ta có thể sử dụng trực tiếp. Nó sẽ có ích hơn để cho việc chúng ta sử dụng nếu như chúng ta chuyển nó qua kiểu dữ liệu json. Cú pháp đó chính là .json().  
## V.	Send data to server.  
Để làm được việc này, dĩ nhiên chúng ta phải dùng phương thức post, là phương thức đẩy dữ liệu lên server. Và nó được dùng như sau.  
`this.http.post(this.exampleUrl, data, options)…`  
đối tượng mà chúng ta truyền vào ở đây là url, data ở dạng string và các options.  
## VI.	Error handling.  
Khi nào đấy chúng ta bị vấn đê trục trặc về input hay output, nó được gọi là ngoại lệ, thì chúng ta phải bắt và xử lí ngoại lệ đấy.  
Phương thức để là việc này là Observable.throw(obj).  
Chúng ta viết một phương thức private, có tên là handleError như ví dụ sau:  
![4](https://github.com/truonganhhoang/int3507-2016/blob/master/PATH/images/Server%20comunication/4.png)  
Chúng ta phải bắt được lỗi ở mỗi object, ở trong một component khi mà chúng ta lấy object đó.  
Ví dụ như :  
![5](https://github.com/truonganhhoang/int3507-2016/blob/master/PATH/images/Server%20comunication/5.png)  
## VII.	Fetch data with http get.  
Giả sử chúng ta có một đường link, trong API là app/heroes.  
Phương thức http.get sẽ thực hiện việc lấy data thông qua giao thức http. Nó trông như sau:  
![6](https://github.com/truonganhhoang/int3507-2016/blob/master/PATH/images/Server%20comunication/6.png)  
Nó sẽ gọi lên server và trả về heroes (là đối tượng).  

# Xem demo phần này mô tả cách server giao tiếp  
![7](https://github.com/truonganhhoang/int3507-2016/blob/master/PATH/images/Server%20comunication/7.png)  
* Providing Http Services  

Chúng ta sử dụng Angular Http client để giao tiếp với server sử dụng giao thức Http request/response. Http client là một trong những dịch vụ trong  Angular HTTP library.  
SystemJ biết làm thế nào để load dịch vụ từ Angular HTTP library khi chúng ta import từ @angular/http vì chúng ta đã đăng kí module đó trong file system.config  
Trước khi sử dụng Http client chúng ta sẽ đăng kí ở service provider với Dependency Injection system  
![8](https://github.com/truonganhhoang/int3507-2016/blob/master/PATH/images/Server%20comunication/8.png)  
Đăng kí ở module gốc là NgModule  
“Tour of Heroes” lấy heroes từ server để hiển thị thành danh sách, add mới heroes và lưu trên server. Sử dụng Angular Http client để giao tiếp thông qua XMLHttpRequest (XHR)  
![9](https://github.com/truonganhhoang/int3507-2016/blob/master/PATH/images/Server%20comunication/9.png)  
ngFor: danh sách heroes, dưới danh sách là input box và button Add Hero, nhập tên => heroes sẽ đk thêm vào db. Sử dụng template reference variable, newHeroName, để lấy giá trị của input ở event (click)  
Click=> get value to component's phương thức “addHero”  
![10](https://github.com/truonganhhoang/int3507-2016/blob/master/PATH/images/Server%20comunication/10.png)  
Angular tiêm “HeroService” trong contructor và component's gọi để duyệt và lưu dữ liệu  
Component không làm việc trức tiếp với Http client. Component không cần biết or không quan tâm lấy dữ liệu ở đâu. Chỉ quan tâm nó đại diện cho HeroService. và sử dụng heroService để gọi hàm  
=> Nguyên tắc: luôn ủy quyền kết nối dữ liệu cho một lớp service hỗ trợ. Ở đây đã tiêm “HeroService” trong contructor  
Fetch data width the HeroService  
![11](https://github.com/truonganhhoang/int3507-2016/blob/master/PATH/images/Server%20comunication/11.png)  
Ở đây HeroService lấy heroes từ server sử dụng Angular Http client server  
Angular Http client server được tiêm vào Hàm khởi tạo HeroService  
Sử dụng http.get() để lấy dữ liệu  
![12](https://github.com/truonganhhoang/int3507-2016/blob/master/PATH/images/Server%20comunication/12.png)  








