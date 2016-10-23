# **Dependency Injection trong Angular 2**

![](https://toidicodedao.files.wordpress.com/2015/09/ioc-and-mapper-in-c-1-638.jpg?w=638&h=372&crop=1)

***
Trong bài trước nhóm đã tìm hiểu tổng quan về Angular 2. Để tìm hiểu rõ hơn, trong bài này nhóm sẽ giới thiệu về một mảng rất quan trọng của Angular 2 đó là Dependency Injection.

## **Định nghĩa và khái niệm về Dependency Injection (DI)**

DI có thể hiểu đơn giản như sau 

* Các module không giao tiếp trực tiếp với nhau, mà thông qua interface. Module cấp thấp sẽ implement interface, module cấp cao sẽ gọi module cấp thấp. Ví dụ: Để giao tiếp với database, ta có interface IDatabase, các module cấp thấp là XMLDatabase, SQLDatabase. Module cấp cao là CustomerBusiness sẽ sử dụng interface IDatabase.
* Việc khởi tạo các module cấp thấp sẽ do DI Container thực hiện. Ví dụ: Trong module CustomerBusiness, ta sẽ không khởi tạo IDatabase db = new XMLDatabase(), việc này sẽ do DI Container thực hiện. Module CustomerBusiness sẽ không biết gì về module XMLDatabase hay SQLDatabase.
* Việc Module nào gắn với interface nào sẽ được config trong code hoặc trong file XML.
* DI được dùng để làm giảm sự phụ thuộc giữa các module, dễ dàng hơn trong việc thay đổi module, bảo trì code và testing.

## Các dạng DI

Có 3 dạng DI đó là:

* Constructor Injection: Các dependency sẽ được container truyền vào (inject vào) 1 class thông qua constructor của class đó. Đây là cách thông dụng nhất.
* Setter Injection: Các dependency sẽ được truyền vào 1 class thông qua các hàm Setter.
* Interface Injection: Class cần inject sẽ implement 1 interface. Interface này chứa 1 hàm tên Inject. Container sẽ injection dependency vào 1 class thông qua việc gọi hàm Inject của interface đó. Đây là cách rườm rà và ít được sử dụng nhất.

![](https://toidicodedao.files.wordpress.com/2015/09/ioc-and-mapper-in-c-8-638.jpg)

## **Ưu và khuyết điểm của DI**

Có thể xem tóm tắt về những ưu và khuyết điểm của DI theo hình dưới đây:

![](https://scontent-hkg3-1.xx.fbcdn.net/v/t34.0-12/14800805_1831565480406881_1564155347_n.jpg?oh=5cecc7f01f63d66c4f1b572dc4466dc3&oe=580FBC44)

## **Dependency Injection là một pattern**

Xem xét ví dụ dưới đây:

`class Car {`

  `constructor() {`

    `this.engine = new Engine();`

    `this.tires = Tires.getInstance();`

    `this.doors = app.get('doors');`

  `}`

`}`

Tất cả những gì tạo ra class Car đều được khởi tạo ở constructor nên :
* Khó để thay đổi và phát triển.
* Khi muốn tạo 1 chiếc ô tô với những yêu cầu đằc biệt là điều rất khó khăn.
* Khó để kiểm tra
* Vì có quá nhiều phụ thuộc liên quan đến nhau Chuyển về 1 dạng tốt hơn

Vì vậy, chúng ta cần loại bỏ bớt các phụ thuộc ở bên trên và được kết quả khả quan hơn.

`class Car {`

  `constructor(engine, tires, doors) {`

    `this.engine = engine;`

    `this.tires = tires;`

    `this.doors = doors;`

  `}`

`}`

Chúng ta đã chuyển các phụ thuộc ở constructor đi và mở rộng các chức năng mới. Và khi cần tạo 1 Car, ta chỉ cần:

`var car = new Car(`

  `new Engine(),`

  `new Tires(),`

  `new Doors()`

`);`

Các phụ thuộc đã được tách ra trong Class qua đó giả quyết vấn đề về phụ thuộc. Chúng ta cũng có thể dừng các bài kiểm tra thông qua Mock

`var car = new Car(`

  `new MockEngine(),`

  `new MockTires(),`

  `new MockDoors()`

`);`

Đây chính là DI và là constructor injection - một trong 3 loại của DI

## Dependency Injection là một framework

Như chúng ta đều biết, Angular 1 nó là hệ thống DI riêng mà cho phép chúng ta để chú thích các dịch vụ và các thành phần khác để cho các DI, những gì phụ thuộc cần phải được khởi tạo. Ví dụ, các mã sau đây cho thấy làm thế nào chúng ta có thể chú thích lớp Car ở Angular 1 

`class Car {`

  `...`

`}`

`Car.$inject = ['Engine', 'Tires', 'Doors'];`

Ta sẽ sử dụng chúng khi cần:

`var app = angular.module('myApp', []);`

`app.service('Car', Car);`

`app.service('OtherService', function (Car) { `

  `// instance of Car available`

`});`

DI hiện vẫn có vấn đề mặc dù:

* Bộ nhớ cache nội bộ: Bất cứ khi nào yêu cầu cho một dịch vụ, nó được tạo ra chỉ một lần mỗi vòng đời ứng dụng.
* Không gian va chạm - Có thể chỉ là một dấu hiệu của một "loại" trong một ứng dụng. Nếu chúng ta có một dịch vụ xe, và có một phần mở rộng của bên thứ ba mà còn giới thiệu một dịch vụ có cùng tên, khi đó sẽ có vấn đề phát sinh.
* Được xây dựng framework: Không có cách nào để chúng ta sử dụng nó tách riêng như một hệ thống độc lập.

## **Dependency Injection trong Angular 2**
Như chúng ta đã biết Dependency Injection chính là xương sống của kiến trúc AngularJS, có có nó mà các thành phần của AngularJS trong quá trình phát triển được cô lập và tách rời nhau, giúp giảm đáng kể thời gian kiểm thử, ghép nối các thành phần với nhau để tạo thành ứng dụng hoàn chỉnh.
Hãy xem sơ đồ minh họa các components được Dependency Injection trong Angular 2: 

![](https://truonganhhoang.gitbooks.io/mot-so-van-de-hien-dai-2015/content/3%20thanh%20phan.png)

Trong Angular 2 DI gồm 3 thành phần cơ bản đó là:

* Injector: Đối tượng injector - cho phép chúng ta sử dụng api để tạo ra các trường phụ thuộc
* Provider: Giống như một chỉ dẫn giúp Injector biết rằng làm thế nào để tạo ra một đối tượng dependency. Mỗi provider đều được cung cấp 1 token dùng để map đến factory function.
* Object: Loại object cần tạo.

### Ví dụ về Dependency Injection trong Angular 2

`class Engine {...}`

`class Transmission {...}`

`@Injectable ()`

`class Car {`

    `engine;`

    `trasmission;`
    
    `constructor (engine Engine, transmission Transmission) {`

        `this.engine = engine;`

        `this.transmission = transmission;`

    `}`

`}`

Angular 1 sử dụng một số API để hỗ trợ dependences injection, hẳn chúng ta còn nhớ những khái niệm dễ gây nhầm lẫn như factory, services, provider, hay constant và value. Một số đối tượng phải injector theo position(ví dụ element), số khác lại dùng name (registrationService). Một số dependences được config bằng required, số khác lại dùng parameter name.

Chính vì vậy mà phiên bản Angular 2 đã được cải tiến và chỉ sử dụng 1 API duy nhất dùng cho việc inject các directive, services hay element. Tất cả chúng đều được inject vào trong các thành phần của component. Và như vậy chúng ta sẽ giới hạn được số API cần phải nghiên cứu và số components cần kiểm tra.

## **Dependencies tạm thời và Child Injectors**

Dependencies tạm thời Nếu chúng ta cần một Dependencies tạm thời, một cái gì đó mà chúng ta muốn có một trường hợp mới mỗi khi chúng ta yêu cầu cho một sự phụ thuộc, chúng ta có hai lựa chọn: Factories có thể quay trở lại trường hợp của các lớp. 

`provide(Engine, {useFactory: () => {`

    `return () => {`

        `return new Engine () ;`

    `}`

`}})`

Chúng ta có thể tạo Child Injectors dùng Injector.resolveAndCreateChild().Một Child Injectors giới thiệu các ràng buộc riêng của mình và một thể hiện của một đối tượng sẽ khác nhau từ dụ các Parent Injectors.

`var injector = ReflectiveInjector.resolveAndCreate([Engine]);`

`var childInjector = injector.resolveAndCreateChild([Engine]);`

`injector.get(Engine) !== childInjector.get(Engine);`

Nó chỉ ra rằng một Child Injectors sẽ tìm kiếm một mã thông báo ràng buộc vào nó là Parent Injectors nếu không có tính ràng buộc đối với các token cung cấp đăng ký trên child injector .

![](https://truonganhhoang.gitbooks.io/mot-so-van-de-hien-dai-2015/content/d%C4%91.png)

Khi Child Injection dưới cùng khi được gọi sẽ sử dụng Engine của Child Injection anh bên trên và Tires,Doors của Parent Injection.

## Để sử dụng DI ở Angular 2

Như các phần trước chúng ta có một Class đơn giản như sau : 

`@Component({`

  `selector: 'app',`

  `template: '<h1>Hello !</h1>'`

`})`

`class App {`

  `name = 'World';`

`}`

Và có 1 service:

`class NameService {`

  `name = 'Pascal';;`

  `getName() {`

    `return this.name;`

  `}`

`}`

Muốn sử dụng được service cần thêm vào boostrap như sau:

`bootstrap(App, [NameService]);`

Sau đó gọi Service qua Contructor Injection.

`class App {`

  `constructor(@Inject(NameService) NameService) {`

    `this.name = NameService.getName();`

  `}`

`}`

Hoặc có thể theo cấu trúc của TypeScript:

`class App {`

  `constructor(NameService: NameService) {`

    `this.name = NameService.getName();`

  `}`

`}`

Hoặc là qua Provider:

`@Component({`

    `selector: 'app',`

    `providers: [NameService],`

`})`

`@View({`

    `template: '<h1>Hello!</h1>'`

`})`

`class App {`

    `...`

`}`


***

Link tham khảo tại:

http://blog.thoughtram.io/angular/2015/05/18/dependency-injection-in-angular-2.html
https://angular.io/docs/ts/latest/guide/hierarchical-dependency-injection.html

***
