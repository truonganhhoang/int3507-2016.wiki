# Structural Directives

## Structural Directives là gì?
Có 3 loại directive trong Angular:

1. Components
2. Attribute directives
3. Structure directives

Component là một directive với một template. Đây là directive phổ biến nhất trong ba directive và chúng ta thường dùng chúng nhiều khi xây dựng ứng dụng.

Attribute directive có thể thay đổi giao diện hay hành vi của một phần tử. NgStyle directive, là một ví dụ, có thể thay đổi nhiều style cho phần tử cùng lúc. Chúng ta có thể sử dụng Attribute directive để làm cho văn bản in đậm, in nghiêng, đổi màu xanh lá bằng cách liên kết nó tới thuộc tính thành phần mà yêu cầu kết quả như vậy.

Structure directives làm thay đổi cấu trúc DOM bằng cách thêm hoặc bớt phần tử DOM. Chúng ta có thể xem ba cách xây dựng cấu trúc chỉ thị trong chương này: ngIf, ngSwitch và ngFor.

## ngIf
Chúng ta sẽ đi sâu vào ngIf. Nó là một ví dụ tuyệt vời của Structure directives nó cần điều kiện boolean để quyết định hiển thị hay không phần tử DOM.
```
<p *ngIf="condition">
  condition is true and ngIf is true.
</p>
<p *ngIf="!condition">
  condition is false and ngIf is false.
</p>
```
ngIf không giấu phần tử, khi điều kiện đúng, đoạn văn đầu có trong DOM, đoạn văn sau không có trong DOM, nó được thay thế bằng thẻ ```<script>```

![](https://angular.io/resources/images/devguide/structural-directives/element-not-in-dom.png)

## Thẻ ```<template>```
Giống như ngIf, chúng ta có thể sử dụng thẻ ```<template>```

Bên ngoài ứng dụng Angular, thẻ ```<template>``` có mặc định CSS là display: none. Nội dung bên trong không hiển thị.

Bên trong ứng dụng, Angular xóa thẻ ```<template>``` và con của chúng.
```
<p>
  Hip!
</p>
<template>
  <p>
    Hip!
  </p>
</template>
<p>
  Hooray!
</p>
```
![](https://angular.io/resources/images/devguide/structural-directives/template-in-out-of-a2.png)

## Dấu (*)
Dấu (*) đơn giản hóa ngIf và ngFor cho người viết và người đọc, nó thay thế cho thẻ ```<template>```
```
<!-- Examples (A) and (B) are the same -->
<!-- (A) *ngIf paragraph -->
<p *ngIf="condition">
  Our heroes are true!
</p>

<!-- (B) [ngIf] with template -->
<template [ngIf]="condition">
  <p>
    Our heroes are true!
  </p>
</template>
```
