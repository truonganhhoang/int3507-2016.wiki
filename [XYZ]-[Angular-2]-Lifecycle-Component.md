## Vòng đời Component
- Một component có một vòng đời được quản lí bởi chính Angular. Angular tạo ra, render nó, tạo và render các con của nó, kiểm tra nó khi thuộc tính của giá trị ràng buộc thay đổi, và hủy bỏ nó trước khi xóa trên phần tử DOM
- Angular đặt ra component lifecycle hooks giúp chúng ta có cái nhìn tổng quan về các thời điểm then chốt và có hành động khi chúng xuất hiện
## Component lifecycle Hooks
- Các thực thể directive và component có một vòng đời do Angular tạo ra, cập nhật và hủy bỏ chúng
- Các nhà phát triển có thể thiết lập các thời điểm then chốt trong vòng đời bằng cách thực thi một hoặc nhiều Lifecycle Hook interfaces trong thư viện Angular core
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
**Directive và Component**
- **ngOnInit:** Khởi tạo directive và component sau khi Angular khởi tạo các thuộc tính của dữ liệu ràng buộc
- **ngOnChanges:** Phản hồi lại sau khi angular cài đặt một thuộc tính dữ liệu ràng buộc. Phương thức nhận một object changes của hiện tại và giá trị trước đó
- **ngDoCheck:** Phát hiện và thực hiện thay đổi. Được gọi mỗi khi tìm thấy thay đổi
- **ngOnDestroy:** Thu hồi trước khi Angular hủy bỏ directive/component. Hủy đăng ký observables và tháo gỡ các sự kiện để tránh tốn bộ nhớ

**Chỉ với Component**
- **ngAfterContentInit**: Sau khi angular xuất content ra view
- **ngAfterContentChecked**: Sau khi Angular kiểm tra sự ràng buộc content để xuất content ra view
- **ngAfterViewInit**: Sau khi Angular tạo ra view của componet
- **ngAfterViewChecked**: Sau khi Angular kiểm tra ràng buộc dữ liệu trên view

## Lifecycle sequence
Sau khi Angular tạo một component hoặc directive mới bằng hàm khởi tạo của nó, nó gọi lifecycle hook methods theo thứ tự sau đây:
- **ngOnChanges**: Trước khi ngOnInit và khi giá trị thuộc tính đầu vào thay đổi
- **ngOnInit:** Tau lần đầu tiên ngOnChanges
- **ngDoCheck:** Trong suốt vòng đời Angular khi phát hiện sự thay đổi 
- **ngAfterContentInit:** Sau khi nội dung được xuất bản
- **ngAfterContentChecked:** Sau mỗi lần kiểm tra nội dung
- **ngAfterViewInit:** Sau khi khởi tạo view của component và view child
- **ngAfterViewChecked:** Sau mỗi lần kiểm tra view của componet và của tập con
- **ngOnDestroy:** Trước khi Angular hủy bỏ directive/component

## Thực hành với Lifecycle
- Example: [https://angular.io/resources/live-examples/lifecycle-hooks/ts/plnkr.html](https://angular.io/resources/live-examples/lifecycle-hooks/ts/plnkr.html)
- Đọc thêm tại đây: [https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html](https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html)
