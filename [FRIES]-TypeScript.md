## TypeScript là gì?
TypeScript là ngôn ngữ chính cho phát triển ứng dụng Angular 2

TypeScript là một dự án kéo dài hơn 3 năm của Microsoft nhằm tạo ra một ngôn ngữ để mở rộng JavaScript, khiến nó trở nên phù hợp hơn với những ứng dụng lớn. Trưởng nhóm dự án nàylà Anders Hejlsberg, cha đẻ của C#, Turbo Pascal và Delphi.

TypeScript là một ngôn ngữ mở rộng cho JavaScript, cung cấp các tính năng hỗ trợ lập trình hướng đối tượng (giống như hướng đối tượng ở các ngôn ngữ C#, Java, ...)

##Tại sao dùng TypeScript?
Là một loại ngôn ngữ do Microsoft phát triển để viết những đoạn code dịch ra Javascript hỗ trợ cho nhiều phiên bản trình duyệt, trình biên dịch TypeScript sẽ giúp biên dịch từ mã TypeScript ra mã JavaScript nên bạn không cần lo lắng tính tương thích của nó với những gì bạn đang dùng. Mã JavaScript được sinh ra bởi TypeScript có thể chạy trên mọi môi trường có hỗ trợ JavaScript mà không cần chỉnh sửa. Mã JavaScript được tạo ra nhỏ gọn và đúng chuẩn nên bạn hoàn toàn yên tâm về chất lượng. Bên cạnh đó, TypeScript hỗ trợ kiểu tĩnh (static type) so với kiểu động (dynamic type) trong JavaScript. Việc này rất có lợi trong quá trình debug và test các ứng dụng lớn.

###Một số ưu điểm chính của TypeScript:
- Hỗ trợ biên dịch ra các phiên bản của JavaScript phổ biến và hiện đại hơn (ES5, ES6)
- Có thể sử dụng TypeScript để phát triển ứng dụng cho backend (NodeJs) hoặc frontend (Angular)
- Tương thích với đa số các thư viện sẵn có của JavaScript
- TypeScript cho phép xây dựng mô hình mã nguồn dựa trên mô hình hướng đối tượng

###Cài đặt
- Trước tiên, bạn phải cài đặt npm (node package manager) (trình quản lí các gói phụ thuộc (dependency package) của nodejs). npm là một thành phần trong phần cài đặt nodejs nên bạn chỉ cần cài đặt gói nodejs là đủ:

Đường dẫn tải nodejs: https://nodejs.org/en/download/

- Tiếp theo, cài đặt gói TypeScript thông qua npm:

Mở của sổ cmd(windows) hoặc terminal(linux/unix) và thực thi đoạn mã sau:
```
npm install -g typescript
```

##tsconfig.json là gì?
tsconfig.json là tệp configuration cho trình dịch của TypeScript

tsconfig.json giúp ta biên dịch mã TypeScript của project hiệu quả hơn

###Ta có thể tạo nhanh tệp tsconfig.json cho project bằng cách
```
tsc --init
```
Tệp `tsconfig.json` sẽ được tạo ở thư mục root của project

`
tsconfig.json
`
```
{
  "compilerOptions": {
    "target": "es5",
    "module": "commonjs",
    "moduleResolution": "node",
    "sourceMap": true,
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "removeComments": false,
    "noImplicitAny": false
  }
}
```

###Dịch các tệp TypeScript bằng câu lệnh:
```
tsc file-name.ts
```

hoặc dịch cả project khi đã có tệp configuration (tsconfig.json):
```
tsc
```

###Một số cờ thông dụng trong tsconfig.json:
- "target": phiên bản JavaScript theo chuẩn ECMA Script muốn dịch
- "sourceMap": true/false định nghĩa tùy chọn muốn tạo ra tệp .map (tệp .map này dùng để khai báo những tệp .ts sang tệp .js, các IDE dùng tệp này để nhận biết các tệp .js hỗ trợ các nhà phát triển trong quá trình debug)
- "removeComments": true/false xóa các dòng bình luận (comment) trong.

Đọc thêm: http://www.typescriptlang.org/docs/handbook/tsconfig-json.html

##TypeScript Typings

Rất nhiều thư viện Javascript, ví dụ như Jquery, Jasmine testing và Angular, mở rộng môi trường JavaScript với những đặc điểm, cú pháp mà trình biên dịch Typescript không hỗ trợ. Khi trình biên dịch không công nhận, nó sẽ báo lỗi

Sử dụng TypeScript files (d.ts files) để báo với trình biên dịch về thư viện mà bạn sử dụng.

TypeScript-aware editors nhận biết những file định dạng tương tự để  hiển thị dạng thông tin về các tính năng của thư viện.

Rất nhiều thư viện bao gồm tệp định nghĩa trong npm packages nơi mà cả trình biên dịch TypeScript và editor có thể tìm thấy. Angular là 1 thư viện như thế, node_modules/@angular/core/ folder của mỗi ứng dụng Angular bao gồm vài d.ts file mô tả những phần của Angular.

Bạn không cần làm gì để có Typings file cho gói thư viện bao gồm d.ts file như tất cả các gói Angular.

###Cài đặt tệp typings:
Rất nhiều thư viện JavaScript thông dụng (jQuery, Lodash, Jasmine) không chứa tệp d.ts trong gói npm. May mắn thay, những tác giả của những bộ thư viện này đã cung cấp tệp riêng biệt d.ts. Tool typings có thể tìm và nạp những tệp .js giúp bạn

Sau khi cài đặt typings tool bằng npm, thêm một câu script (postinstall) để tool chạy tự động, sau khi npm cài đặt kết thúc.

`package.json`
```
{
  "scripts": {
    "postinstall": "typings install"
  }
}
```
Ví dụ, ta tạo một project demo chứa các thư viện liên quan:

`typings.json`
```
{
  "globalDependencies": {
    "core-js": "registry:dt/core-js#0.0.0+20160725163759",
    "jasmine": "registry:dt/jasmine#2.2.0+20160621224255",
    "node": "registry:dt/node#6.0.0+20160909174046"
  }
}
```

Project demo bao gồm 3 typings (d.ts):

* core-js dịch ES2015/2016 phù hợp với các phiên bản trình duyệt
* jasmine: Cung cấp test framework
* node: Cung cấp môi trường nodejs

Nếu postintall đã được khai báo trong package.json, bạn có thể dùng câu lệnh sau để dịch:
```
npm run typings install
```
hoặc, xem những tệp typings đã được cài đặt:
```
npm run typings list
```
Đọc thêm: https://github.com/typings/typings