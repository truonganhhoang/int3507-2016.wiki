_Bài viết này chưa hoàn chỉnh._

_Pipes thay đổi giá trị hiển thị trong một template._

Mọi ứng dụng bắt đầu với các nhiệm vụ có vẻ đơn giản: lấy dữ liệu, biến đổi chúng, hiển thị tới người dùng.

Khi có dữ liệu, ta có thể đưa giá trị `toString` của nó trực tiếp tới view. Điều này ít khi có lợi cho trải nghiệm của người dùng. Ví dụ, người dùng cần một ngày sinh đơn giản như `April 15, 1988` thay vì định dang gốc `Fri Apr 15 1988 00:00:00 CMT-0700 (Pacific Daylight Time)`.

Angular pipes là một cách thay đổi giá trị hiển thị mà ta có thể khai báo trong HTML! Thử ví dụ tại [đây](https://angular.io/resources/live-examples/pipes/ts/plnkr.html).

## Sử dụng Pipes
Một pipe lấy dữ liệu như đầu vào và biến đổi nó thành đầu ra mong muốn. Chúng ta sẽ minh họa bằng việc biến đổi ngày sinh của một component thành một định dạng ngày thân thiện với người dùng hơn.

    import { Component } from '@angular/core';

    @Component({
      selector: 'hero-birthday',
      template: `<p>The hero's birthday is {{ birthday | date }}</p>`
    })

    export class HeroBirthdayComponent {
       birthday = new Date(1988, 3, 15); // April 15, 1988
    }

Bên trong biểu thức nội suy ta đưa giá trị `birthday` của component qua [pipe operator](https://angular.io/docs/ts/latest/guide/template-syntax.html#pipe) ( | ) tới hàm [Date pipe](https://angular.io/docs/ts/latest/api/common/index/DatePipe-pipe.html) bên phải. Mọi pipe đều hoạt động như thế thế này.

## Pipes dựng sẵn
Angular đi kèm với với các pipe như `DatePipe`, `UpperCasePipe`, `LowerCasePipe`, `CurrencyPipe`, và `PercentPipe`. Chúng đều sẵn dùng cho bất kì template nào.

> Xem thêm về các pipe dựng sẵn tại [API Reference](https://angular.io/docs/ts/latest/api/#!?apiFilter=pipe).

> Angular không có `FilterPipe` hay `OrderByPipe` vì một vài lý do được giải thích ở phụ lục bên dưới.

## Parameterizing a Pipe

## Chaining pipes

## Custom pipes

##Power Boost Calculator (extra-credit)

##Pipes and Change Detection
### No pipe
### Flying Heroes pipe

##Pure and Impure Pipes
### Pure pipes
### Impure pipes
### An impure _FlyingHeroesPipe_
### An impure _AsyncPipe_
### An impure caching pipe
### _JsonPipe_
### Pure pipes and pure functions