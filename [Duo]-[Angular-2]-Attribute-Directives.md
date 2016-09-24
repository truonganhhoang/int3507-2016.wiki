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
Một attribute directive tối thiểu cần một controller class với `@Directive`, xác định selector gắn với directive. Controller class cài đặt hành vi mong muốn cho directive.

#### Bản nháp
Tạo một folder cho project (`attribute-directives`) và theo các bước trong [QuickStart](https://github.com/truonganhhoang/int3507-2016/wiki/%5BDuo%5D-%5BAngular-2%5D-QuickStart).

> Hoặc, bắt đầu bằng cách [download QuickStart](https://github.com/angular/quickstart/blob/master/README.md).

Tạo file `highlight.directive.ts` trong folder `app` với đoạn code sau:

    import { Directive, ElementRef, Input, Renderer } from '@angular/core';

    @Directive({ selector: '[myHighlight]' })
    export class HighlightDirective {
        constructor(el: ElementRef, renderer: Renderer) {
            renderer.setElementStyle(el.nativeElement, 'backgroundColor', 'yellow');
        }
    }

Chúng ta bắt đầu bằng việc import từ Angular `core`. Ta cần `Directive` cho `@Directive` decorator, `ElementRef` để [inject](https://angular.io/docs/ts/latest/guide/dependency-injection.html) tới constructor truy cập tới DOM element, `Renderer` để thay đổi style cho DOM element. Ta chưa cần `Input` ngay nhưng ta sẽ cần nó ở phần sau.

Sau đó ta khai báo directive metadata theo một object như một tham số cho hàm `@Directive` decorator.

`@Directive` cần CSS selector để xác định HTML trong template gắn với directive. [CSS selector cho một attribute](https://developer.mozilla.org/en-US/docs/Web/CSS/Attribute_selectors) là tên của attribute trong ngoặc vuông. Selector cho directive của ta là `[myHighlight]`. Angular sẽ tìm các element trong template có attribute là `myHighlight`.

> **Sao không gọi là "highlight"?**

> _highlight_ là cái tên nghe thuận hơn so với _myHighlight_ và nó cũng sẽ hoạt động nếu ta đặt tên như thế.

> Tuy nhiên, chúng tôi khuyến cáo chọn tên cho selector với một tiền tố (prefix) để đảm bảo nó không bị xung đột với các HTML attribute khác. Điều này cũng giúp tránh rủi ro xung đột với tên directive từ bên thứ ba.

> Ta **không** đặt prefix cho `highlight` với `**ng**`. Nó dành riêng cho Angular

> Ta cần prefix của riêng mình, thường ngắn gọn, nên tạm thời đặt là `my`.

Sau `@Directive` metadata là controller class, bao gồm logic cho directive. Ta export `HighlightDirective` để cho phép truy cập từ các component khác.

Angular tạo ra một biến từ directive controller class đối với mỗi phần tử phù hợp, đưa Angular ElementRef và Renderer vào trong hàm khởi tạo(constructor). ElementRef là service mà cho chúng ta có thể truy cập trực tiếp vào phần tử DOM thông qua các biến nativeElement và với Renderer thì chúng ta có thể thiết kế style cho từng các phần tử. 

### Sử Dụng Attribute Directive
File AppComponent có thể sử dụng để test `HighlightDirective`. Ta đưa ra một template mà sử dụng bên directive như 1 thuộc tính đối với phần tử paragraph (p). Trong angular, thẻ <p> sẽ được dùng như một thuộc tính host.

Chũng ta sẽ đưa template vào file `app.component.html` như sau:

    <h1>My First Attribute Directive</h1>
    <p myHighlight>Highlight me!</p>

Trong lúc này, file AppComponent sẽ như sau:

    import { Component } from '@angular/core';
      @Component({
      selector: 'my-app',
      templateUrl: 'app/app.component.html'
    })
    
    export class AppComponent { }

Ta thêm import vào file `app.module.ts` để có thể bắt được 'Highlight' directive, sau đó thêm class đó vào phần declarations NgModule metadata để Angular có thể nhận biết được directive và gọi myHighlight ở trong template đó ra:

    import { NgModule } from '@angular/core';
    import { BrowserModule } from '@angular/platform-browser';
    import { AppComponent } from './app.component';
    import { HighlightDirective } from './highlight.directive';
    @NgModule({
      imports: [ BrowserModule ],
      declarations: [
        AppComponent,
        HighlightDirective
      ],
      bootstrap: [ AppComponent ]
    })
    export class AppModule { }
 
Sau đó, ta chạy chương trình và thấy được directive `highlights` trong paragraph. 

![Màn hình](http://c8.staticflickr.com/6/5700/29812598431_403a4e1c4c.jpg)

Angular tìm thấy thuộc tính `myHighlight` ở trong thẻ `<p>`. Angular đã tảo một biến của `HighlightDirective` class, lấy tham chiếu đến phần tử mà ta đã đặt thẻ `<p>` background là màu vàng và đưa nó vào hàm khởi tạo(constructor).

### Phản hồi với tác động từ người dùng

Ta chưa hài lòng về việc đơn giản chỉ đặt màu cho phần tử. Directive còn có thể đặt màu đối với tác động của người dùng. Cụ thể hơn là việc ta muốn đổi màu khi mà người dùng hovers phần tử đó.

Để làm điều này, ta cần:
 - xác định khi nào người dùng hovers trong hoặc ngoài phần tử.
 - trả lại những hành động tương ứng bằng việc cài đặt và xóa đi màu sách color đó.
Ta sẽ cài đặt biến `@HostListener` gọi methods khi event đó xảy ra
    @HostListener('mouseenter') onMouseEnter() {
    /* . . . */
    }
    
    @HostListener('mouseleave') onMouseLeave() {
    /* . . . */
    }
We'll need to

detect when the user hovers into and out of the element,
respond to those actions by setting and clearing the highlight color, respectively.
We apply the @HostListener decorator to methods which are called when an event is raised.

### Phản hồi với tác động từ người dùng
### Bind to a second property
### Tổng kết


Tham khảo bài viết gốc tại [đây](https://angular.io/docs/ts/latest/guide/attribute-directives.html#!#respond-to-user).