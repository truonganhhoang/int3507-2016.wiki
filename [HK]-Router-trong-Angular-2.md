#  ROUTER TRONG ANGULAR2
## Khái niệm Router trong Angular2
Trình duyệt là một mô hình của ứng dụng chuyển hướng. Khi nhập vào một URL trên thanh địa chỉ của trình duyệt và điều hướng tới trang khác của ứng dụng. Ta bấm vào liên kết trên trang và trình duyệt điều hướng tới một trang mới. Khi muốn trở lại trang trước đó , nhấn nút trở lại,  trình duyệt sẽ điều hướng và chuyển tiếp thông qua lịch sử của trang mà ta thấy.
Trong Angular 2, Router cho phép chuyển hướng từ khung nhìn này sang khung nhìn khác như người sử dụng thao tác trên các ứng dụng. Nó có thể thể hiện một URL của trình duyệt như một chỉ dẫn để hướng đến một khung nhìn của client và truyền tham số tùy chọn với sự hỗ trợ của View component để quyết định những nội dung hiển thị.
## Import Router
Router là một dịch vụ tùy chọn, vì không phải tất cả các ứng dụng đều cần định tuyến.Tùy thuộc vào yêu cầu của người lập trình mà cần thư viện Router khác nhau. Router trình bày các thành phần đặc biệt của một URL nhất định. Nó không phải là thành phần cốt lõi của Angular. Nó nằm trong  gói thư viện riêng,@angular/router. Ta import những gì cần giống như từ một số Angular package khác.

`import { RouterModule }   from '@angular/router';`

## Cấu hình các tuyến đường của Router
Mỗi ứng dụng sẽ có một router. Khi URL của trình duyệt thay đổi, router sẽ cho một tìm kiếm tương ứng, từ đó có thể xác định được các component để hiển thị.
Một router không có đường đi cho đến khi ta cấu hình nó. Ta bootstrap ứng dụng với một loạt các tuyến đường mà ta sẽ cung cấp cho hàm chức năng.
Ví dụ:

`import { RouterConfig } from '@angular/router';`

`import { AboutComponent } from 'app/about.component';`

`import { HomeComponent } from 'app/home.component';`

`export const routes: RouterConfig = [`

  `{ path: '', component: HomeComponent }`

  `{ path: 'about', component: AboutComponent }`

`];)`

## Routes
 Các Routes là mảng các tuyến đường dùng để định nghĩa các tuyến đường , lập thành phần một đường dẫn URL cho một component.

## Router Outlet
Router Outlet là một thành phần của  thư viện router.
 Các Router Outlet chỉ thị cho router nơi đưa ra nội dung của khung nhìn.

`<!-- Routed views go here -->`

`<router-outlet></router-outlet>`

Sau đó, bất cứ khi nào cần chuyển đổi tuyến đường, nội dung sẽ được trả lại ở vị trí của thẻ **router outlet**. Nếu chuyển sang trang /login, các nội dung được đưa ra bởi các **LoginComponent** sẽ được đặt ở đó.

## Router Link
Nếu muốn điều hướng giữa các tuyến đường , ta sử dụng các **Router Link** chỉ thị.
Các URL  có thể đến trực tiếp từ thanh địa chỉ của trình duyệt. Nhưng hầu hết, ta sẽ điều hướng như một số hành động của người dùng như bấm vào thẻ neo. Ta thêm một **RouterLink** chỉ thị cho các thẻ neo.
Ta có thêm một **RouterLinkActive** chỉ thị cho mỗi thẻ neo để thêm hoặc loại bỏ các class CSS cho các phần tử khi liên kết **Router Link** trở thành hoạt động.  **RouterLinkActive**  có thể được thêm trực tiếp trên phần tử hoặc trên các phần tử cha.

`import { Component } from '@angular/core';`

`@Component({`

  `selector: 'demo-app',`

  `template: ``

    `<a [routerLink]="['/']">Home</a>`

    `<a [routerLink]="['/about']">About</a>`

    `<div class="outer-outlet">`

      `<router-outlet></router-outlet>`

    `</div>`
  ```
`})`

`export class AppComponent { }`

## Router State
Sau khi kết thúc vòng đời của mỗi điều hướng thành công, router xây dựng một cây **ActivateRoute** các đối tượng, tạo nên tình trạng hiện nay của router. Chúng ta có thể  truy cập **Router State** từ bất cứ vị trí nào của ứng dụng.
Các **Router State** cung cấp cho ta phương pháp để đi lên và xuống cây ActivateRoute từ bất cứ hướng nào để lấy thông tin ta cần từ routes parent, child.

### Link tham khảo
https://angular.io/docs/ts/latest/guide/router.html.                             
https://coryrylan.com/blog/introduction-to-angular-2-routing.
