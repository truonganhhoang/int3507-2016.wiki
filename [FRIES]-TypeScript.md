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

##tsconfig.json là gì?
tsconfig.json là tệp configuration cho trình dịch của TypeScript (để hiểu sâu hơn, các bạn có thể tìm hiểu ở đây: http://www.typescriptlang.org/docs/handbook/tsconfig-json.html)

###Ta có thể tạo nhanh tệp tsconfig.json cho project bằng cách
```
tsc --init
```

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
