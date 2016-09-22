_Bài viết này chưa hoàn chỉnh._

Một **Attribute** directive thay đổi giao diện hoặc hành vi của một DOM element.

Trong trang này chúng ta sẽ
- tạo một attribute directive để thay đổi background color
- áp dụng attribute directive cho một element trong template
- phản hồi đối với event từ người dùng
- pass value tới diirective sử dụng data binding

Thử [ví dụ](https://angular.io/resources/live-examples/attribute-directives/ts/plnkr.html).

### Tổng quan về Directives
Có 3 loại directive trong Angular:

1. Components
2. Structure directives
3. Attribute directives

Một _Component_ là một directive với một template. Đây là directive phổ biến nhất trong ba directive và chúng ta thường dùng chúng nhiều khi xây dựng ứng dụng.

[_Structural_ directive](https://angular.io/docs/ts/latest/guide/structural-directives.html) có thể thay đổi DOM layout bằng cách thêm hay bớt DOM element. [NgFor](https://angular.io/docs/ts/latest/guide/template-syntax.html#ngFor) và [NgIf](https://angular.io/docs/ts/latest/guide/template-syntax.html#ngIf) là hai ví dụ quen thuộc.

