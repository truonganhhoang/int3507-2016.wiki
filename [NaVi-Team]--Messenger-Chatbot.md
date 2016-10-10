# Hướng dẫn sử dụng nền tảng Messenger Chatbot

## 1. Mục tiêu & Các nội dung sẽ trình bày
### 1.1 Mục tiêu
#### Sau khi đọc wiki này, bạn sẽ có thể:
* Hiểu biết cơ bản về nền tảng Messenger Chatbot và ứng dụng của nó
* Hiểu cách thức hoạt động, nguyên lý của Messenger Chatbot
* Tự xây dựng được một Chatbot đơn giản

### 1.2 Các nội dung sẽ trình bày
* [Giới thiệu về nền tảng Messenger Chatbot](https://github.com/trieudh58/int3507-2016/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-s%E1%BB%AD-d%E1%BB%A5ng-messenger-chatbot-platform---%28T%C3%A1c-gi%E1%BA%A3%3A-nh%C3%B3m-NaVi%29/_edit#2-gi%E1%BB%9Bi-thi%E1%BB%87u-v%E1%BB%81-n%E1%BB%81n-t%E1%BA%A3ng-messenger-chatbot)
  * [Nền tảng Messenger Chatbot là gì?](https://github.com/trieudh58/int3507-2016/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-s%E1%BB%AD-d%E1%BB%A5ng-messenger-chatbot-platform---%28T%C3%A1c-gi%E1%BA%A3%3A-nh%C3%B3m-NaVi%29/_edit#21-n%E1%BB%81n-t%E1%BA%A3ng-messenger-chatbot-l%C3%A0-g%C3%AC)
  * [Ứng dụng của Chatbot trong cuộc sống hiện tại và tương lai?](https://github.com/trieudh58/int3507-2016/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-s%E1%BB%AD-d%E1%BB%A5ng-messenger-chatbot-platform---%28T%C3%A1c-gi%E1%BA%A3%3A-nh%C3%B3m-NaVi%29/_edit#22-%E1%BB%A8ng-d%E1%BB%A5ng-c%E1%BB%A7a-chatbot-trong-cu%E1%BB%99c-s%E1%BB%91ng-hi%E1%BB%87n-t%E1%BA%A1i-v%C3%A0-t%C6%B0%C6%A1ng-lai)
  * [Tại sao xây dựng Chatbot từ nền tảng Facebook Messenger?](https://github.com/trieudh58/int3507-2016/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-s%E1%BB%AD-d%E1%BB%A5ng-messenger-chatbot-platform---%28T%C3%A1c-gi%E1%BA%A3%3A-nh%C3%B3m-NaVi%29/_edit#23-t%E1%BA%A1i-sao-x%C3%A2y-d%E1%BB%B1ng-chatbot-t%E1%BB%AB-n%E1%BB%81n-t%E1%BA%A3ng-facebook-messenger)
* [Bắt tay làm một thử một Chatbot đơn giản](https://github.com/trieudh58/int3507-2016/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-s%E1%BB%AD-d%E1%BB%A5ng-messenger-chatbot-platform---%28T%C3%A1c-gi%E1%BA%A3%3A-nh%C3%B3m-NaVi%29/_edit#3-b%E1%BA%AFt-tay-l%C3%A0m-m%E1%BB%99t-th%E1%BB%AD-m%E1%BB%99t-chatbot-%C4%91%C6%A1n-gi%E1%BA%A3n)
  * [Các thành phần cần thiết](https://github.com/trieudh58/int3507-2016/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-s%E1%BB%AD-d%E1%BB%A5ng-messenger-chatbot-platform---%28T%C3%A1c-gi%E1%BA%A3%3A-nh%C3%B3m-NaVi%29/_edit#31-c%C3%A1c-th%C3%A0nh-ph%E1%BA%A7n-c%E1%BA%A7n-thi%E1%BA%BFt)
  * [Cơ chế hoạt động của Chatbot](https://github.com/trieudh58/int3507-2016/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-s%E1%BB%AD-d%E1%BB%A5ng-messenger-chatbot-platform---%28T%C3%A1c-gi%E1%BA%A3%3A-nh%C3%B3m-NaVi%29/_edit#32-c%C6%A1-ch%E1%BA%BF-ho%E1%BA%A1t-%C4%91%E1%BB%99ng-c%E1%BB%A7a-chatbot)
  * [Cách xây dựng từng thành phần nhỏ](https://github.com/trieudh58/int3507-2016/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-s%E1%BB%AD-d%E1%BB%A5ng-messenger-chatbot-platform---%28T%C3%A1c-gi%E1%BA%A3%3A-nh%C3%B3m-NaVi%29/_edit#33-c%C3%A1ch-x%C3%A2y-d%E1%BB%B1ng-t%E1%BB%ABng-th%C3%A0nh-ph%E1%BA%A7n-nh%E1%BB%8F)
  * [Hướng dẫn chi tiết](https://github.com/trieudh58/int3507-2016/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-s%E1%BB%AD-d%E1%BB%A5ng-messenger-chatbot-platform---%28T%C3%A1c-gi%E1%BA%A3%3A-nh%C3%B3m-NaVi%29/_edit#33-c%C3%A1ch-x%C3%A2y-d%E1%BB%B1ng-t%E1%BB%ABng-th%C3%A0nh-ph%E1%BA%A7n-nh%E1%BB%8F)
* [Tài liệu tham khảo](https://github.com/trieudh58/int3507-2016/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-s%E1%BB%AD-d%E1%BB%A5ng-messenger-chatbot-platform---%28T%C3%A1c-gi%E1%BA%A3%3A-nh%C3%B3m-NaVi%29/_edit#4-t%C3%A0i-li%E1%BB%87u-tham-kh%E1%BA%A3o)

## 2. Giới thiệu về nền tảng Messenger Chatbot
### 2.1 Nền tảng Messenger Chatbot là gì?
* Chatbot: là một chương trình máy tính có khả năng tiến hành hội thoại thông qua phương thức văn bản (textual) hoặc thính giác (auditory) [\[1\]](https://en.wikipedia.org/wiki/Chatterbot). Hiểu một cách đơn giản hơn: Thay vì trò chuyện (text/voice chat) với người, bạn có thể trò chuyện với một chương trình máy tính đã được lập trình sẵn, có khả năng hiểu câu nói của bạn ở một mức độ nhất định, và tự động trả lời bạn.
* Messenger Chatbot: Trong hội thảo F8 [\[2\]](http://newsroom.fb.com/news/2016/04/messenger-platform-at-f8), Facebook giới thiệu Chatbot trên nền tảng Messenger. Theo đó, Facebook Messenger sẽ cung cấp các API của Messenger, cho phép người dùng có thể  lập trình những Chatbots có khả năng hội thoại với con người thông qua ứng dụng này.

### 2.2 Ứng dụng của Chatbot trong cuộc sống hiện tại và tương lai?
* Ứng dụng của Chatbot: chia làm  4 use cases chính [\[3\]](http://tomtunguz.com/bot-use-cases/)
  * Support - Hỗ trợ (dịch vụ chăm sóc khách hàng,...)
  * Alert - Thông báo, cảnh báo (thời tiết, gửi tin tức đã được cá nhân hóa theo sở thích cho độc giả,...)
  * Booking - Đặt hàng trực tuyến (đặt vé máy bay, shopping,...)
  * Search/Input - Tìm kiếm (địa điểm ăn uống, du lịch,...)
* Tham khảo thêm các ý tưởng cụ thể [tại đây](https://blog.exponea.com/full-guide-chatbot-use-cases-brands)

* Ví dụ: 
  * Chăm sóc khách hàng: Thay vì thuê 100 nhân viên chăm sóc khách hàng, ngồi chat trực tuyến với người dùng qua Facebook Messenger, thì bạn có thể xây dựng một Chatbot có khả năng tương tác tại một thời điểm với hàng chục nghìn khách hàng (và nhiều hơn thế nữa). Hiệu quả kinh tế mà Chatbot mang lại quả là rất tiềm năng. Tuy nhiên, để làm được một Chatbot thực sự "mạnh", đủ khả năng "chăm sóc" hàng chục nghìn cá thể người không ai giống ai, là một điều không hề dễ dàng. Sự thông minh của Chatbot phụ thuộc rất nhiều vào cách mà chúng ta lập trình ra nó :smiling_imp: 
  * Đặt vé máy bay: Thay cho việc khách hàng phải vào website tìm vé với 1 loạt các lựa chọn query phức tạp rắc rối về thời gian bay, sân bay, hãng máy bay, chuyến nào rẻ chuyến nào đắt,... Thì với Chatbot, thứ duy nhất khách hàng phải làm là "trò chuyện" với Chatbot những thứ mình muốn (tôi đang ở ..., tôi muốn đến ... bằng hãng hàng không ... Tôi muốn đến nơi lúc ... giờ). Chatbot sẽ tự động tìm kiếm vé máy bay phù hợp và gửi lại khách hàng. Tìm kiếm và thanh toán chưa bao giờ tiện lợi và dễ dàng đến thế :open_mouth: 

### 2.3 Tại sao xây dựng Chatbot từ nền tảng Facebook Messenger? [\[4\]](https://www.quora.com/Is-Facebooks-Messenger-chatbot-platform-worth-building-for)
* Hơn 900 triệu người sử dụng ứng dụng Messenger mỗi tháng. Đây là một thị trường khổng lồ mà ta có thể khai thác thông qua Chatbot.
* Chatbot giúp người dùng dễ dàng tiếp cận với thương mại hơn so với các phương thức truyền thống
* Tương lai có khả năng thay thế các ứng dụng hiện tại. Người dùng không còn phải phân vân là nên tải ứng dụng nào trên store để dùng nữa.
* Chatbot cho phép người dùng tương tác bằng cách sử dụng hội thoại bằng ngôn ngữ tự nhiên.
* Chatbot thực sự đang tạo ra một cuộc cách mạng trong chăm sóc khách hàng (customer service)
* Hơn 10000 lập trình viên đã sử dụng Facebook API để phát triển Chatbot. Hơn 11000 Chatbot đã được xây dựng. [\[5\]](http://venturebeat.com/2016/06/30/facebook-messenger-now-has-11000-chatbots-for-you-to-try/)

## 3. Bắt tay làm một thử một Chatbot đơn giản
### 3.1 Các thành phần cần thiết
* 1 Facebook page: tất nhiên rồi. Để giao tiếp được với người dùng cuối, bạn cần một trang Facebook để  người dùng chat thông qua messenger.
* 1 Facebook app: App là trung gian giao tiếp giữa Page và back-end server của bạn. Tại đây bạn sẽ đăng ký messenger platform để sử dụng Chatbot
* 1 Back-end server: Facebook app sẽ gửi dữ liệu tin nhắn của người dùng lên back-end server này. Tại đây, dữ liệu sẽ được xử lý, sau đó gửi trả lại cho Facebook app, và chuyển đến người dùng cuối. Back-end server hoạt động dưới dạng API. Facebook hỗ trợ một số công nghệ để làm API. Trong phạm vi bài hướng dẫn này, chúng ta sẽ sử dụng Nodejs. Tất nhiên, trên server sẽ cần cài đặt nhiều thứ hơn nữa, chúng ta sẽ tìm hiểu cụ thể ở phần sau.

### 3.2 Cơ chế hoạt động của Chatbot
Quá trình từ khi người dùng cuối gửi một tin nhắn đến Chatbot, đến lúc Chatbot trả lời lại:
* Người dùng nhắn tin cho Page.
* App mà bạn đã tạo và subscribe vào Page sẽ chuyển tin nhắn của người dùng vừa gửi, thông qua webhook mà bạn đã định nghĩa sẵn trong app đó để chuyển dữ liệu tin nhắn đến web server.
* Tại server, các dữ liệu này được xử lý (xử lý ngôn ngữ tự nhiên chẳng hạn) tùy vào mục đích sử dụng, tạo ra tin dữ liệu sẵn sàng trả về cho người dùng. Facebook cung cấp khá đa dạng các loại [mẫu tin nhắn](https://developers.facebook.com/docs/messenger-platform/send-api-reference) để Chatbot trả lời người dùng.
* Server gọi đến facebook api để gửi trả tin nhắn. App nhận dữ liệu và chuyển ra Page để hiện thị tới người dùng.

### 3.3 Cách xây dựng từng thành phần nhỏ
* Tạo một Facebook page: [xem tại đây](https://www.facebook.com/business/learn/set-up-facebook-page)
* Tạo một Facebook app: [xem tại đây](https://developers.facebook.com/docs/apps/register)
* Liên kết app và page: [xem tại đây](https://developers.facebook.com/docs/messenger-platform/product-overview/setup#app_and_page_setup)
* Cài đặt webhook (một URI để facebook app call đến khi có tin nhắn): [xem tại đây](https://developers.facebook.com/docs/messenger-platform/product-overview/setup#webhook_setup)
* Tạo một server (chạy ubuntu chẳng hạn) và cài Nodejs lên đó. (tự search cách làm)
* Tạo chứng chỉ bảo mật SSL cho server, có thể dùng free service từ CloudFlare (tự search cách làm). Bước này khá quan trọng, vì URI trong cài đặt webhook trên yêu cầu một liên kết là https, chứ không được dùng http.
* Clone chatbot sample app của facebook về server: [source code tại đây](https://github.com/fbsamples/messenger-platform-samples)
* Lấy các thông tin `appSecret`, `pageAccessToken`, `validationToken` ([xem cách lấy](https://developers.facebook.com/docs/messenger-platform/product-overview/setup#page_access_token)) và điền vào file `node/config/default.json`
* Chạy `npm install` từ project root dir là `messenger-platform-samples/node` để cài đặt các thư viện cần thiết.
* Sửa file `app.js` sao cho cấu hình phù hợp với server của bạn. Nếu dùng SSL của CloudFlare thì có một lưu ý là chỉ một số cổng nhất định được enable, [xem chi tiết](https://support.cloudflare.com/hc/en-us/articles/200169156-Which-ports-will-CloudFlare-work-with-)
* Cuối cùng, chạy `node app.js`. Server lúc này sẵn sàng lắng nghe các lời gọi (API calls) từ facebook app.
* Quay lại facebook app để [test webhook](https://developers.facebook.com/docs/messenger-platform/product-overview/setup#webhook_setup). Nếu test thành công, nghĩa là bạn đã cài đặt thành công và Chatbot đã sẵn sàng hoạt động.
* Chatbot của bạn hiện tại đã có thể chạy, và làm được một số việc đơn giản như:
  * Trả lại một số mẫu tin nhắn nhất định khi bạn chat đúng rule. VD: 'button', 'generic', 'quick reply',...[see more](https://developers.facebook.com/docs/messenger-platform/product-overview/conversation)
  * Echo lại tất cả các tin nhắn của bạn

### 3.4 Hướng dẫn chi tiết
#### Cấu trúc thư mục
- `config/`: chứa các biến môi trường dùng chung cho cả project. Các biến này được mô tả trong file `default.json` dưới dạng `key:value`.

  Ví dụ ta cần đọc giá trị của `pageAccessToken` thì ta có thể đạt được bằng cách gọi: `config('pageAccessToken')`; trong đó `config` thực chất là một thư viện giúp đọc file `config/default.json` - sẽ giới thiệu về thư viện trong mục `node_modules` dưới đây.
  
- `node_modules/`: là folder chứa các thư viện (libs/dependencies) hỗ trợ nodejs. Các thư viện được quản lý bởi `npm` ([node package management](https://www.npmjs.com/)).
  
  npm hỗ trợ việc cài đặt, gỡ và quản lý các thư viện mà ta cần sử dụng trong project. Các mô tả về project đều nằm trong file `package.json` mà ta có thể tạo ra bằng lệnh `npm init` từ Terminal (hoặc có thể tạo tay).
  
  `package.json` cũng ở dạng json (key:value). Các thư viện nodejs được khai báo trong `dependencies` của file này. Dưới đây là một ví dụ:
  ```json
  // package.json
  {
    "name": "messenger-get-started", 
    "version": "1.0.0", 
    "description": "Get started example for Messenger Platform",
    "main": "app.js",
    "scripts": {
      "start": "node app.js",
      "lint": "jshint --exclude node_modules .",
      "test": "echo \"Error: no test specified\" && exit 1"
    },
    "repository": {
      "type": "git",
      "url": "https://github.com/fbsamples/messenger-platform-samples.git"
    },
    "author": "Facebook",
    "license": "ISC",
    "dependencies": {
      "body-parser": "^1.15.0",
      "config": "^1.20.4",
      "ejs": "^2.4.2",
      "express": "^4.13.4",
      "request": "^2.72.0"
    },
    "engines": {
      "node": "~4.1.2"
    }
  }
  ```
- `public/`: chứa các content static để gửi đi (ảnh, video, audio, html files...)

- `views/`: views engine phục vụ xem trên trình duyệt. Không cần quan tâm file này.

- `app.js`: file chính của cả chương trình. Trong code mẫu của facebook, họ để chung code ở mỗi một file này, còn khi chúng ta làm product thật thì hiển nhiên phải cấu trúc lại thư mục, không thể để code ở chung một file được.

- `package.json`: như đã giới thiệu, là file mô tả project (tựa như pom.xml của maven). File này được đọc và ghi bởi `npm`

#### Chạy thử bot
- Bước 1: Clone mã nguồn từ repo này về `git clone https://github.com/trieudh58/messenger-chatbot-guideline.git`

- Bước 2: Download và cài đặt Nodejs [tại đây](https://nodejs.org/en/download/).

- Bước 3: Cài đặt các thư viện
  - 3.1: Chạy `cmd` tại thư mục `messenger-chatbot-guideline`
  
  - 3.2: Chạy lệnh `npm install` để cài các thư viện. Sau khi chạy xong, sẽ xuất hiện thư mục mới là `node_modules`. Bên trong thư mục này chứa các thư viện cần thiết để chạy được app.
  
- Bước 4: Chạy app: Từ `cmd` gõ `node app.js`
  
  Nếu thành công, sẽ xuất hiện dòng `Node app is running on port 3000`.
  
- Bước 5: Cài 1 phần mềm tên là `ngrok` để kết nối localhost:3000 (nơi đang chạy nodejs service) với thể giới internet bên ngoài. Hiểu nôm na là `ngrok` sẽ cung cấp 1 proxy để routing traffic (hoặc request) từ bên ngoài đến localhost:3000. Các bước thực hiện:
  - 5.1: Tải `ngrok` [tại đây](https://ngrok.com/) - không cần đăng ký tài khoản đâu nhé.
  
  - 5.2: Copy file vừa tải (và giải nén nếu cần) ra `Desktop/`. Chạy cmd tại `Desktop/` và gõ `ngrok.exe http 3000` (đối với windows) hoặc `./ngrok http 3000` (đối với ubuntu).
  
  Kết quả (như hình dưới). Để ý dòng `https://c34e8dd3.ngrok.io` -> Đây là thứ mà ta sẽ dùng trong phần **webhook** của facebook
  
  ![ngrok-png](https://github.com/trieudh58/messenger-chatbot-guideline/blob/master/screenshots/ngrok.PNG)
  
- Bước 6: Tạo một **Facebook Page**: [vào đây](https://www.facebook.com/pages/create/) rồi tự tạo một page. Giả sử ta đã tạo thành công được một page tên là `Cwat`

- Bước 7: Tạo một **Facebook App**: [vào đây](https://developers.facebook.com/docs/apps/register) làm theo hướng dẫn và tạo một facebook app với tên bất kỳ. Lưu ý là phải đăng ký tài khoản developers với facebook. Tạo xong, giả sử tên app là `cwat`

- Bước 8: 
  - 8.1: Vào trang quản lý App, trong phần **Product** chọn **Add Product**, chọn **Messenger** ở mục **Product Setup** phía bên tay phải 
  
  ![app-add-product](https://github.com/trieudh58/messenger-chatbot-guideline/blob/master/screenshots/app-add-product.PNG)
  
  - 8.2: Chọn mục Messenger\Settings, Chọn Page và generate một token. Copy lại vào paste giá trị vào `pageAccessToken` trong `config/default.json` 
  
  ![token-generate](https://github.com/trieudh58/messenger-chatbot-guideline/blob/master/screenshots/token-generation.PNG)
  
  - 8.3: Subscribe Page vào App: ![page-subscribe](https://github.com/trieudh58/messenger-chatbot-guideline/blob/master/screenshots/page-subscribe.PNG)
  
  - 8.4: Thêm webhook: URL là địa chỉ mà `ngrok` đã tạo cho ta ở bước 5.2, cộng thêm `/webhook`. Đồng thời điên địa chỉ này (không bao gồm `/webhook` vào `serverURL` trong `config\default.json`)
  
  Vào App Dashboard. Trong mục App Secret, chọn Show để lấy giá trị `appSecret`. Copy vào trong `config\default.json` 
  
  ![app-secret](https://github.com/trieudh58/messenger-chatbot-guideline/blob/master/screenshots/app-secret.PNG)
  
  Mục `Verify Token` thì điền `my_token`, đồng thời điền `my_token` cho giá trị của `validationToken` trong file `config/default.json` 
  
  ![webhook](https://github.com/trieudh58/messenger-chatbot-guideline/blob/master/screenshots/webhook.PNG)
  
  Lưu ý: Điền file `config/default.json` trước, sau đó save lại. Sau đó trong giao diện của faceook app, điền webhook URL, verify token và ấn Verify.
  File `config/default.json` có dạng như sau: 
  
  ![config-default-json](https://github.com/trieudh58/messenger-chatbot-guideline/blob/master/screenshots/default-json.png)
  
- Bước 9: Vào chat với page đã subscribe để test thử bot. 

  Bot chưa được public nên chỉ có admin chat là bot sẽ nhận request để trả lời. Tính năng mặc định của bot là trả lời một số tin nhắn theo mẫu (VD: 'image', 'receipt', 'quick reply',...), còn lại bot sẽ echo mọi tin nhắn đến khác.

## 4. Tài liệu tham khảo
* [1]: [Chatbot definition - wikipedia](https://en.wikipedia.org/wiki/Chatterbot)
* [2]: [Messenger at F8 Conference](http://newsroom.fb.com/news/2016/04/messenger-platform-at-f8)
* [3]: [4 use cases of Chatbot](http://tomtunguz.com/bot-use-cases/)
* [4]: [Resons to start using Messenger Chatbot platform](https://www.quora.com/Is-Facebooks-Messenger-chatbot-platform-worth-building-for)
* [5]: [11000 chatbots are available to try](http://venturebeat.com/2016/06/30/facebook-messenger-now-has-11000-chatbots-for-you-to-try/)
* [More Chatbot applications](https://blog.exponea.com/full-guide-chatbot-use-cases-brands)
* [Facebook sample code for messenger platform](https://github.com/fbsamples/messenger-platform-samples)