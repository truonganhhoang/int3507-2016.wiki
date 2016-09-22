_Bài viết này chưa hoàn chỉnh._

Một **Attribute** directive thay đổi giao diện hoặc hành vi của một DOM element.

Trong bài viết này chúng ta sẽ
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

Một _Attribute_ directive có thể thay đổi giao diện hay hành vi của một element. [NgStyle](https://angular.io/docs/ts/latest/guide/template-syntax.html#ngStyle) directive, là một ví dụ, có thể thay đổi nhiều element style cùng lúc.

Chúng ta sẽ tự tạo attribute directive để đặt background color khi người dùng hover trên element đó.

> Chúng ta không cần _bất kỳ_ directive nào để cài background color. Ta có thể cài với [Style Binding](https://angular.io/docs/ts/latest/guide/template-syntax.html#style-binding) như thế này:

    /p [style.background]="'lime'"/ I am green with envy!</p>
> Nhưng mà như thế thì không vui bằng tư tạo directive. :>
>
> Hơn nữa, chúng ta không chỉ cài background color; mà ta sẽ _thay đổi_ màu dựa trên tác động của người dùng, mouse hover.

### Tạo attribute directive đơn giản
### Phản hồi với tác động từ người dùng
### Bind to a second property
### Tổng kết

Tham khảo bài viết gốc tại [đây](https://angular.io/docs/ts/latest/guide/attribute-directives.html#!#respond-to-user).