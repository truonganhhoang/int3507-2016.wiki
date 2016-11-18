# Xây dựng ứng dụng đầu tiên bằng angular 2.
## Môi trường phát triển
Trước tiên chúng ta cần cài đặt nodejs trên máy tính.
Sau đó tạo một thư mục dự án mới có tên là angular2. Sau đó trỏ cmd vào thư mục dự án đó.
Thêm mới file _tsconfig.json_ . File này để thiết lập các cấu hình biên dịch TypeScript.  
![1](https://github.com/truonganhhoang/int3507-2016/blob/master/PATH/images/Angular%202/1.PNG)  
Tiếp tục thêm file _typings.json_ vào thư mục của dự án. Bởi vì có rất nhiều thư viện JavaScript mở rộng trong môi trường JavaScript với các tính năng và cú pháp khiến TypeScript nhầm lẫn khi biên dịch. Do đó chúng ta cần định nghĩa rõ ràng chúng trong file này.
![2](https://github.com/truonganhhoang/int3507-2016/blob/master/PATH/images/Angular%202/2.PNG)  
Thêm file _package.json_ vào thư mục dự án  
![3](https://github.com/truonganhhoang/int3507-2016/blob/master/PATH/images/Angular%202/3.PNG)  
Các lập trình viên ứng dụng Angular thường dùng _npm_ để cài đặt các thư viện cần thiết. Angular cũng khuyến khích thiết lập các thư viện đó trong:  
* `dependencies`: các thư viện yêu cầu trong môi trường triển khai.  
* `devDependencies`: các thư viện yêu cầu trong môi trường phát triển.  

Ngoài ra trong file _package.json_ cũng thiết lập một vài scripts khi chạy ứng dụng với _npm_ như:  
* `npm start`: chạy biên dịch và server cùng một lúc, cả 2 đều trong "watch mode".  
* `npm run tsc`: chạy biên dịch TypeScript một lần.  
* `npm run lite`: chạy "lite-server".  
* `npm run typings`: chạy công cụ typings.  
* `npm run postinstall`: gọi _npm_ tự động sau khi cài đặt thành công. Script này đã được định nghĩa trong file _typings.json_.  

Cài đặt các món chúng ta đã thiết lập ở trên bằng cách gõ lệnh `npm install` trong cmd.  
Như vậy chúng ta đã cài đặt xong môi trường phát triển, giờ thì bắt đầu code ứng dụng.  
## Angular Component  
Tạo một thư mục con có tên là _app_ trong thư mục _angular2_.  
Thêm file _app.component.ts_  
![4](https://github.com/truonganhhoang/int3507-2016/blob/master/PATH/images/Angular%202/4.PNG)  
AppComponent là gốc rễ của ứng dụng. Mọi ứng dụng Angular đều có ít nhất 1 component gốc, thông thường đặt tên là AppComponent.  
Các component là các khối được xây dựng cơ bản của ứng dụng Angular. Một component có nhiệm vụ điều khiển một phần màn hình hoặc một view hoặc thông qua một template có liên quan.  
## Main.ts  
Thêm file _main.ts_ vào thư mục app  
![5](https://github.com/truonganhhoang/int3507-2016/blob/master/PATH/images/Angular%202/5.PNG)  
Chúng ta import 2 thứ mà chúng ta cần để chạy ứng dụng  
* Chức năng bootstrap của thư viện browser trong Angular 2  
* Component gốc của ứng dụng: AppComponent  

Sau đó chúng ta gọi `bootstrap` với `AppComponent`  
## Thêm HTML  
File _index.html_ là một trang web lưu trữ ứng dụng.  
Di chuyển ra thư mục angular2 và tạo file index.html  
![6](https://github.com/truonganhhoang/int3507-2016/blob/master/PATH/images/Angular%202/6.PNG)  
Có 3 phần đáng chú ý trong file HTML trên:  
* Load các thư viện JavaScript cần thiết  
* Cấu hình SystemJS - nơi mà chúng ta cũng import và dùng file main vừa viết ở trên  
* Thẻ _<my-app>_ trong thẻ _<body>_ là nơi ứng dụng của chúng ta tồn tại trong đó.  

## Thêm Style  
![7](https://github.com/truonganhhoang/int3507-2016/blob/master/PATH/images/Angular%202/7.PNG)  

## Biên dịch ứng dụng  
Chạy lệnh `npm start` để biên dịch ứng dụng, ta sẽ thấy ứng dụng hiện trên trình duyệt  

_Tài liệu tham khảo: https://angular.io/_


