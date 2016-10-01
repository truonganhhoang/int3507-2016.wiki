_Bài viết này chưa hoàn chỉnh._

_Pipes thay đổi giá trị hiển thị trong một template._

Mọi ứng dụng bắt đầu với các nhiệm vụ có vẻ đơn giản: lấy dữ liệu, biến đổi chúng, hiển thị tới người dùng.

Khi có dữ liệu, ta có thể đưa giá trị `toString` của nó trực tiếp tới view. Điều này ít khi có lợi cho trải nghiệm của người dùng. Ví dụ, người dùng cần một ngày sinh đơn giản như `April 15, 1988` thay vì định dang gốc `Fri Apr 15 1988 00:00:00 CMT-0700 (Pacific Daylight Time)`.

Angular pipes là một cách thay đổi giá trị hiển thị mà ta có thể khai báo trong HTML! Thử ví dụ tại [đây](https://angular.io/resources/live-examples/pipes/ts/plnkr.html).

## Sử dụng Pipes
Một pipe lấy dữ liệu như đầu vào và biến đổi nó thành đầu ra mong muốn. Chúng ta sẽ minh họa bằng việc biến đổi ngày sinh của một component thành một định dạng ngày thân thiện với người dùng hơn.

    // app/hero-birthday1.component.ts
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

## Đặt tham số cho một pipe
Một pipe có thể nhận các tham số để điều chỉnh đầu ra của nó. Ta thêm tham số cho pipe với dấu hai chấm ( : ) và theo sau bởi giá trị tham số (ví dụ, `currency:'EUR'`). Nếu pipe nhận nhiều tham số, ta tách biệt chúng bằng các dấu hai chấm (ví dụ, `slice:1:5`).

Ta sẽ thay đổi template của ngày sinh để cho date pipe tham số định dạng. Sau khi định dạng ngày sinh April 15th, nó sẽ render thành **04/15/88**:

    <p>The hero's birthday is {{ birthday | date:"MM/dd/yy" }} </p>

Giá trị tham số có thể là bất kì [template expression](https://angular.io/docs/ts/latest/guide/template-syntax.html#template-expressions) hợp lệ nào như một string hay một component property. Nói cách khác, ta có thể điều khiển định dạng thông qua binding tương tự như việc điều khiển giá trị ngày sinh.

    app/hero-birthday2.component.ts (template)
    template: `
      <p>The hero's birthday is {{ birthday | date:format }}</p>
      <button (click)="toggleFormat()">Toggle Format</button>
    `

Ta cũng sẽ thêm button cho template để gắn sự kiện click tới phương thức `toggleFormat()` của component. Phương thức này chuyển đổi `format` của component giữa `shortDate` và `fullDate`.

    // app/hero-birthday2.component.ts (class)
    export class HeroBirthday2Component {
      birthday = new Date(1988, 3, 15); // April 15, 1988
      toggle = true; // start with true == shortDate
   
      get format()   { return this.toggle ? 'shortDate' : 'fullDate'; }
      toggleFormat() { this.toggle = !this.toggle; }
    }

Khi click button, ngày hiển thị sẽ thay đôi giữa "**04/15/1999**" và "**Friday, April 15, 1988**".

![](https://angular.io/resources/images/devguide/pipes/date-format-toggle-anim.gif)

Tìm hiểu thêm về tùy chọn định dạng `DatePipes` tại [API Docs](https://angular.io/docs/ts/latest/api/common/index/DatePipe-class.html).

## Liên kết các pipe
Ta có thể liên kết các pipe với nhau. Trong ví dụ dưới đây, ta liên kết ngày sinh cho `DatePipe` rồi tới `UpperCasePipe` để có thể hiển thị ngày sinh dạng in hoa `**APR 15, 1988**`.

    {{ birthday | date:'fullDate' | uppercase }}

## Pipe tự tạo
Ta có thể tự tạo pipe. Dưới đây là pipe tự tạo `ExponentialStrengthPipe`:

    // app/exponential-strength.pipe.ts
    import { Pipe, PipeTransform } from '@angular/core';
    /*
     * Raise the value exponentially
     * Takes an exponent argument that defaults to 1.
     * Usage:
     *   value | exponentialStrength:exponent
     * Example:
     *   {{ 2 |  exponentialStrength:10}}
     *   formats to: 1024
    */
    @Pipe({name: 'exponentialStrength'})
    export class ExponentialStrengthPipe implements PipeTransform {
      transform(value: number, exponent: string): number {
        let exp = parseFloat(exponent);
        return Math.pow(value, isNaN(exp) ? 1 : exp);
      }
    }

Lưu ý:
- Pipe là một class với pipe metadata.
- Pipe class implements phương thức `transform` của interface `PipeTransform`, nhận giá trị đầu vào và theo sau bởi các tham số rồi trả về giá trị đã được thay đổi.
- Mỗi đối số trong phương thức `transform` tương ứng với một tham số được truyền vào pipe. Trong ví dụ trên là `exponent`.
- Ta cho Angular biết đây là pipe bằng `@Pipe` decorator được import từ thư viện core.
- `@Pipe` decorator cho phép định nghĩa tên pipe ta sẽ sử dụng. Trong ví dụ trên là `exponentialStrength`.

Giờ ta cần component để mô tả pipe.

    //app/power-booster.component.ts (template)
    <p>Super power boost: {{ 2 | exponentialStrength: 10 }}</p>

![](https://angular.io/resources/images/devguide/pipes/power-booster.png)

Lưu ý:
- Ta sử dụng pipe tự tạo tương tự như pipe dựng sẵn.
- Phải thêm pipe vào trong mảng `declarations` của AppModule.

## Pipe và Phát hiện Thay đổi
Component trong ví dụ này phát hiện sự thay đổi và hiển thị danh sách flying hero trong mảng `heroes`.

    // app/flying-heroes.component.html
    New hero:
    <input type="text" #box
            (keyup.enter)="addHero(box.value); box.value=''"
            placeholder="hero name">
    <button (click)="reset()">Reset</button>
    <div *ngFor="let hero of heroes">
      {{hero.name}}
    </div>

Component thêm hero vào mảng, và có thể reset mảng đó.

    //app/flying-heroes.component.ts
    export class FlyingHeroesComponent {
      heroes: any[] = [];
      canFly = true;
      constructor() { this.reset(); }

      addHero(name: string) {
        name = name.trim();
        if (!name) { return; }
        let hero = {name, canFly: this.canFly};
        this.heroes.push(hero);
      }

      reset() { this.heroes = HEROES.slice(); }
    }

Đây là `FlyingHeroesPipe` theo mẫu pipe tự tạo ta đã biết.

    // app/flying-heroes.pipe.ts
    import { Pipe, PipeTransform } from '@angular/core';

    import { Flyer } from './heroes';

    @Pipe({ name: 'flyingHeroes' })
    export class FlyingHeroesPipe implements PipeTransform {
      transform(allHeroes: Flyer[]) {
        return allHeroes.filter(hero => hero.canFly);
      }
    }

Khi ta chạy ví dụ trên, mọi hero ta thêm đều là flying hero nhưng không có hero nào hiển thị.

Dù ta không có kết quả mong muốn, nhưng lý do không phải là do Angular. Nó chỉ sử dụng thuật toán phát hiện thay đổi khác - cái mà bỏ qua những thay đổi trong một danh sách hay bất kì phần tử nào trong đó.

Ta đang thêm hero mới vào mảng `heroes`. Tham chiếu tới mảng không thay đổi, vẫn là mảng đó. Đó là những gì Angular quan tâm. Từ góc nhìn của nó, _cùng mảng, không thay đổi, không cập nhật hiển thị_.

Ta có thể sửa nó. Hãy tạo một mảng mới với hero mới được thêm vào và gán lại cho `heroes`. Lần này Angular phát hiện tham chiếu cho mảng thay đổi. Nó thực hiện pipe và cập nhật hiển thị mảng mới bao gồm flying hero mới.

_Nếu ta **thay đổi** mảng, pipe không thực hiện và cập nhật hiển thị; nếu ta **thay thế** mảng, pipe sẽ thực thi và cập nhật hiển thị.

![](https://angular.io/resources/images/devguide/pipes/flying-heroes-anim.gif)

Thông thường ta không biết khi nào dữ liệu thay đổi, nhất là khi ứng dụng thay đổi dữ liệu theo nhiều cách. Hơn nữa, không nên phá vỡ thiết kế của cả một component để hỗ trợ pipe. Ta làm mọi cách để giữ cho component class độc lập với HTML.

Lúc này ta nên xem xét kiểu pipe khác để lọc flying hero, _impure pipe_.

## Pure and Impure Pipes
Có hai loại pipe: **pure** và **impure**. Pipe mặc định là pure. Ta xác định một pipe là impure bằng việc cài pure flag là false.

    @Pipe({
      name: 'flyingHeroesImpure',
      pure: false
    })

Nhưng trước hết hãy tìm hiểu sự khác biệt giữa _pure_ và _impure_.

### Pure pipes
### Impure pipes
### An impure _FlyingHeroesPipe_
### An impure _AsyncPipe_
### An impure caching pipe
### _JsonPipe_
### Pure pipes and pure functions