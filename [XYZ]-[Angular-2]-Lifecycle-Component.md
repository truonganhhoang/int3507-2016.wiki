## Component
- Mỗi ứng dụng được cấu trúc như một cây component. Mỗi nút bao gồm các thành phần chính là file Component và file Template
- Root Component là thành phần cao nhất chứa các thành phần (component) còn lại.

## Vòng đời Component
- Một component có một vòng đời được quản lí bởi chính Angular. Angular tạo ra, render nó, tạo và render các con của nó, kiểm tra nó khi thuộc tính của giá trị ràng buộc thay đổi, và hủy bỏ nó trước khi xóa trên phần tử DOM.
- Angular đặt ra component lifecycle hooks giúp chúng ta có cái nhìn tổng quan về các thời điểm then chốt và có hành động khi chúng xuất hiện. Bằng việc thêm các hành động vào các component lifecycle hook, ta có thể thực hiện, lặp lại các hành động khi các sự kiện tương ứng trong vòng đời của component xảy ra.

## Component lifecycle Hooks
- Là 'điểm neo' các mốc sự kiện quan trọng trong vòng đời của component, từ khi nó được tạo ra và hủy bỏ.
- Các Component lifecycle hooks cho phép gán các hành động cụ thể sẽ được thực hiện tại thời điểm tương ứng với hook trong vòng đời của component.
- Các thực thể directive và component có một vòng đời do Angular tạo ra, cập nhật và hủy bỏ chúng
- Các nhà phát triển có thể thiết lập các thời điểm then chốt trong vòng đời bằng cách thực thi một hoặc nhiều Lifecycle Hook interfaces trong thư viện Angular core.

## Lifecycle Sequence
- Khi một component được khởi tạo, sau khi hoàn thành hàm constructor, Angular sẽ gọi đến hook **ngOnChanges**. **ngOnChanges** bắt các thay đổi của giá trị khởi tạo được truyền vào component, được lặp đi lặp lại nhiều lần trong suốt vòng đời của component.
- Kết thúc **ngOnChanges**, Angular tiếp tục gọi đến **ngOnInit**. Đây là hook được gọi một lần duy nhất, ngay sau khi **ngOnChanges** đầu tiên hoàn tất.
- Tiếp đó, Component tiến hành render view, truyền dữ liệu vào view, Angular gọi đến hook **ngAfterContentInit** và khi hoàn tất gọi đến hook **ngAfterContentChecked** sau khi đã kiểm tra dữ liệu lấy từ bên ngoài vào view.
- Khi render view của component, Angular gọi đến **ngAfterViewInit**, sau đó gọi hook **ngAfterViewChecked** khi đã kiểm tra xong dữ liệu trên view của component
- Cuối cùng, khi ta gọi đến hàm hủy của Class, Angular sẽ gọi và thực hiện các hành động trong hook **ngOnDestroy** trước khi thực hiện hàm hủy và kết thúc vòng đời của component.

## Sử dụng các Component Lifecycle Hooks
- Mỗi thực thể có một phương thức hook đơn mà tên của nó là tên của interface có tiền tố ng.
Trong ví dụ, `OnInit` interface có một phương thức hook có tên là `ngOnInit`. Chúng ta phải implement nó trong class component, giống như ví dụ này:<br>
**peek-a-boo.component.ts**
<pre>
export class PeekABoo implements OnInit {
  constructor(private logger: LoggerService) { }

  // implement OnInit's `ngOnInit` method
  ngOnInit() { this.logIt(`OnInit`); }

  protected logIt(msg: string) {
    this.logger.log(`#${nextId++} ${msg}`);
  }
}
</pre>

Không có directive hoặc component nào sẽ implement tất cả chúng và chỉ một số hooks có ý nghĩa cho các component. Angular chỉ gọi một directive/component phương thức hook nếu chúng được định nghĩa

Dưới đây là một số các phương thức component lifecycle hook<br>
**Sử dụng chung cho cả Directive và Component**
- **ngOnInit:** Khởi tạo directive và component sau khi Angular khởi tạo các thuộc tính của dữ liệu ràng buộc
- **ngOnChanges:** Phản hồi lại sau khi angular cài đặt một thuộc tính dữ liệu ràng buộc. Phương thức nhận một object changes của hiện tại và giá trị trước đó
- **ngDoCheck:** Phát hiện và thực hiện thay đổi. Được gọi mỗi khi tìm thấy thay đổi
- **ngOnDestroy:** Thu hồi trước khi Angular hủy bỏ directive/component. Hủy đăng ký observables và tháo gỡ các sự kiện để tránh tốn bộ nhớ

**Chỉ với Component**
- **ngAfterContentInit**: Sau khi angular xuất content ra view
- **ngAfterContentChecked**: Sau khi Angular kiểm tra sự ràng buộc content để xuất content ra view
- **ngAfterViewInit**: Sau khi Angular tạo ra view của componet
- **ngAfterViewChecked**: Sau khi Angular kiểm tra ràng buộc dữ liệu trên view

## Lưu ý: Constructor và OnInit
- Constructor là phương thức khởi tạo mặc định của class, thực hiện khi class  được khởi tạo.
- NgOnInit là một hook vòng đời, được gọi bởi Angular2 để chỉ rõ Angular đã hoàn thành việc tạo ra component.
- Không nên lấy dữ liệu về khi khởi tạo bởi constructor theo khuyến cáo lập trình thì càng gọn nhẹ càng tốt. Vì vậy, nên sử dụng NgOnInit để lấy dữ liệu vào component ngay sau khi khởi tạo



## Thực hành với Lifecycle
- Example: [https://angular.io/resources/live-examples/lifecycle-hooks/ts/plnkr.html](https://angular.io/resources/live-examples/lifecycle-hooks/ts/plnkr.html)
- Đọc thêm tại đây: [https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html](https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html)

Ví dụ dưới đây giải thích các thức hoạt động của các lifecycle hooks thông qua một series các ví dụ được biểu diễn bằng các components dưới sự điều khiển của `App Component`.

Dưới đây là mô tả ngắn gọn cho các ví dụ nhỏ:

| Component       | Description          |
| ------------- |-------------| 
|Peek-a-book | Giải thích từng lifecycle hook. Mỗi phương thức hook được in ra trên màn hình |
|Spy  | Các directives cũng có các lifecycle hook. `SpyDirective` thể hiện khi các phần tử spies được tạo ra hoặc hủy bỏ, bằng cách sử dụng `ngOnInit` và `ngOnDestroy`. Ví dụ này áp dụng `SpyDirective` cho thẻ `div` trong `ngFor` khi lặp các `hero` bởi `SpyComponent`|
| OnChanges | Hiểu cách Angular gọi `ngOnChanges` hook với một `changes` object mỗi khi một thuộc tính đầu vào của component thay đổi. |
|Do Check| Thực hiện phương thức `ngDoCheck` khi phát hiện thay đổi. Hiểu cách Angular gọi hook này và xem nó thực hiện thay đổi |
|AfterView| Thể hiện cách Angular định nghĩa một view. Giải thích phương thức `ngAfterViewInit` và `ngAfterViewChecked`|
|AfterContent| Thể hiện cách ánh xạ content ra một component và cách phân biệt các content được ánh xạ từ các view con. Giải thích phương thức `ngAfterContentInit` và `ngAfterContentChecked`|
|Counter| Giải thích sự tổ hợp của một component và một directive và từng hooks của nó. Trong ví du này, `CounterComponent` hiển thị sự thay đổi mỗi khi component cha tăng thuộc tính đầu vào. Trong lúc đó, `SpyDirective` sẽ được thực hiện để `CounterComponet` thấy nơi nó đi vào, được khởi tạo và hủy bỏ. |

## Peek-a-boo: tất cả các hook
![peek](https://angular.io/resources/images/devguide/lifecycle-hooks/peek-a-boo.png)
## Spying OnInit and OnDestroy
![spy](https://angular.io/resources/images/devguide/lifecycle-hooks/spy-directive.gif)

###OnInit
###OnDestroy

##OnChanges
![onChanges](https://angular.io/resources/images/devguide/lifecycle-hooks/on-changes-anim.gif)

##DoCheck
![docheck](https://angular.io/resources/images/devguide/lifecycle-hooks/do-check-anim.gif)

##AfterView
![afterview](https://angular.io/resources/images/devguide/lifecycle-hooks/after-view-anim.gif)

##AferContent

### Content projection
![aftercontent](https://angular.io/resources/images/devguide/lifecycle-hooks/projected-child-view.png)
### AfterContent hooks
