# FAQ Bot - Nhóm NSFW
## Mô tả
>FAQ Bot trả lời các câu hỏi thường gặp về Windows ví dụ như cách khắc phục lỗi màn hình xanh, cách kết nối bluetooth, cách sử dụng Cortana,....  
Chatbot sử dụng [Microsoft Bot Framework](https://dev.botframework.com/).  
Chatbot có thể được tích hợp vào các channel như Skype, Slack, Facebook Messenger, Kik, Group Me, ....  

## Bot Framework Overview
>Microsoft Bot Framework là một cung cấp toàn diện để xây dựng và triển khai bots chất lượng cao cho người dùng của bạn để tận hưởng những trải nghiệm hội thoại yêu thích của họ. Các nhà phát triển khi viết bots đều phải đối mặt với cùng các vấn đề: bots yêu cầu cơ bản I/O; chúng phải có kỹ năng ngôn ngữ và đối thoại; chúng phải hiệu quả, nhanh nhạy và khéo léo; và chúng phải kết nối với người sử dụng - lý tưởng trong bất kỳ cuộc hội thoại và ngôn ngữ người dùng chọn. Bot Framework cung cấp những gì bạn cần để xấy dựng, kết nối, quản lý và công bố bot thông minh: tương tác tự nhiên bất cứ khi nào người dùng đang nói chuyện - từ văn bản/sms đến Skype, Slack, Facebook Messenger, Kik, Office 365 mail và các dịch vụ phổ biến khác.

![Bot Framework Diagram](http://docs.botframework.com/en-us/images/faq-overview/botframework_overview_july.png)

## Bot Builder SDK
>Bot Builder SDK là một SDK mã nguồn mở được lưu trữ trên [Github](https://github.com/Microsoft/BotBuilder) cung cấp mọi thứ bạn cần để xây dựng những đoạn hội thoại tuyệt vời với Nodejs, .Net và REST API.

![Bot Builder SDK](https://docs.botframework.com/en-us/images/faq-overview/bot_builder_sdk_july.png)

## Bot Framework Developer Portal
>Bot Framework Developer Portal cho phép bạn kết nối bot của bạn trực tiếp từ text/sms tới Skype, Slack, Facebook Messenger, Kik, Office 365 mail và các dịch vụ khác. Chỉ cần đăng ký bot của bạn, cấu hình các kênh mong muốn cà công bố chúng trong mục Bot Directory. Tất cả bot đã đăng ký với Bot Framework được tự động cấu hình làm việc với Skype và Web.

![Bot Framework Developer Portal](https://docs.botframework.com/en-us/images/faq-overview/developer_portal_july.png)

## Bot Directory
>Bot Directory là danh mục công khai các bot đã đăng ký thông qua Developer Portal. Người dùng có thể khám phá, tìm kiếm và thêm bot vào hội thoại từ Bot Directory. Hiện tại có khoảng hơn 35 bot trên Bot Directory.

![Bot Directory](https://docs.botframework.com/en-us/images/faq-overview/bot_directory_july.png)

## Who are the target users for the Bot Framework? How will they benefit?
> Bot Framework là mục tiêu của những người phát triển muốn tạo ra một dịch vụ với giao diện bot tuyệt vời.  
Là một người tham gia vào Bot Framework, bạn có thể tận dụng:
- Tự động cấu hình trên Skype và web.
- Có thể nhúng bot vào một trang web.
- Bình thường hóa thẻ tự động để bot của bạn đáp ứng qua các kênh khác nhau.
- Direct Line API có thể sử dụng để kết nối bot của bạn với ứng dụng của bạn.
- Công cụ gỡ lỗi Bot Framework Emulator (online/offline).
- Dịch vụ mở rộng mạnh mẽ để làm cho bot của bạn thông minh hơn thông qua Cognitive Services ví dụ như LUIS cho sự hiểu biết ngôn ngữ, Translation để dịch tự động cho 30 ngôn ngữ, FormFlow tạo ra dòng suy tư cho bot.

## Cài đặt Bot Application Templates (.NET)
1. Cài đặt phần mềm
 * Visual Studio 2015 (bản mới nhất) - có thể download bản community miễn phí tại [đây](www.visualstudio.com)
 * Quan trọng: cập nhật tất cả VS extension đến bản mới nhất Tools->Extensions and Updates->Updates
2. Download và cài đặt Bot Application template
 * Download file template tại [đây](http://aka.ms/bf-bc-vstemplate).
 * Lưu file zip vừa download vào đường dẫn  
 "%USERPROFILE%\Documents\Visual Studio 2015\Templates\ProjectTemplates\Visual C#\"
3. Mở Visual Studio
4. Tạo 1 project C# mới sử dụng Bot Application template
 ![](https://docs.botframework.com/en-us/images/connector/connector-getstarted-create-project.png)
 
5. Templates có chức năng của Echo Bot: nhận text từ người dùng và trả về độ dài của đoạn text
 ## Emulator
 Sử dụng Bot Framework Emulator để test Bot của bạn  
 Download và cài đặt tài [đây](https://emulator.botframework.com/)  
 Sau khi cài đặt, khởi động Bot của bạn trong Visual Studio sử dụng trình duyệt làm Application host.( như trong hình sử dụng Microsoft Edge)
  
  ![](https://docs.botframework.com/en-us/images/connector/connector-getstarted-start-bot-locally.png)

  Đây là  file Default.htm trên MS Edge
  ![](https://docs.botframework.com/en-us/images/connector/connector-getstarted-bot-running-localhost.png)

  Khởi động Bot Framework Emulator lên
  ![](https://github.com/Microsoft/BotFramework-Emulator/wiki/content/Connect_Localhost_Credentials.png)

## Xem hướng dẫn tạo bot đơn giản qua video:
[![](http://i3.ytimg.com/vi/spj9YOsKKXc/maxresdefault.jpg)](https://www.youtube.com/watch?v=spj9YOsKKXc)
## Reuse our project
### Requirement
* Bạn cần có tài khoản Microsoft, sử dụng nó để đang nhập vào Bot Framework và [Microsoft Azure](https://portal.azure.com)
* Cài đặt Visual Studio 2015.
* Cài đặt Emulator và Skype để test bot.
* Cài đặt Sql Server của Microsoft. Xem hướng dẫn cài tại [đây](https://opalisman.wordpress.com/2015/12/16/mssql-cai-dat-mssql-server-2016/).

### Source code overview
* Mở file 'FAQ Bot.sln', chương trình Visual Studio khởi động và chạy FAQ Bot project.
* Phần xử lý của bot tập trung chủ yếu ở file FaqDialog.cs. 

> Hàm **StartAsync** được gọi đầu tiên khi người dùng lần đầu trò chuyện với bot, sau đó được chuyển tới hàm **MessageReceivedAsync** qua lệnh **context.Wait(this.MessageReceivedAsync)**. Hàm này đóng vai trò xử lý của bot, được chia ra các trường hợp bằng if else. </br>
Khi người dùng gõ "faq" thì bot trả lại danh sách các danh mục thông qua việc kết nối với database và câu lệnh sql, list danh mục được hiển thị theo kiểu carousel (list theo chiều ngang) - do tổng số danh mục là 15 nên để theo kiểu này sẽ hợp lý hơn, do max 1 list carousel là 10 nên được tách làm 2, danh mục thì được hiển thị bằng [HeroCard](https://docs.botframework.com/en-us/csharp/builder/sdkreference/attachments.html). </br>
Sau khi chọn danh mục, bot nhận tên danh mục rồi trả lại các câu hỏi của danh mục đó cũng thông qua database như khi lấy danh sách danh mục. Sau khi chọn câu hỏi, bot trả về câu trả lời kèm theo link, đối với các câu hỏi có các câu hỏi nhỏ hơn, bot liệt kê các câu hỏi nhỏ ra cho người dùng, còn đối với các câu hỏi không nằm trong database sẽ được tìm kiếm trên google sử dụng google custum search api. </br>
Các câu lệnh if else còn lại xử lý khi người dùng cần hỗ trợ, hay cảm ơn, hoặc cần trò chuyện với con người.

* Bot Configure: 
File Web.config chứa các thành phần cần config của bot. </br>
Quan trọng ở phần **appSettings**, bạn cần điền BotId, MicrosoftAppId, MicrosoftAppPassword. Giá trị của chúng mặc định là null, sau khi bạn register bot của bạn lên Bot Directory, các giá trị đó sẽ được cấp cho bạn.
* Sql Database: 
được lưu trên Azure, bạn có thể làm việc với nó thông qua Visual Studio hoặc Microsoft Sql Server Management Studio (đăng nhập với tài khoản bạn dùng với Azure).
Database diagram gồm 2 table:

Table: categories

| Property | Type | Description |
| -------- | ---- | ----------- |
| category_id | int (auto increment) not null | id của danh mục |
| category_name | nvarchar not null | tên danh mục |
| category_image | nvarchar not null | link ảnh của danh mục |

Table: help

| Property | Type | Description |
| -------- | ---- | ----------- |
| id | int (auto increment) not null | id của câu hỏi |
| category_id | int not null | id của danh mục |
| question | nvarchar not null | câu hỏi |
| sub_question | nvarchar | câu hỏi nhỏ |
| answer | nvarchar not null | câu trả lời |
| link | nvarchar not null | link câu trả lời |

Xem hướng dẫn add database vào bot tại [đây](http://aihelpwebsite.com/Blog/EntryId/13/Implementing-A-SQL-Server-Database-With-The-Microsoft-Bot-Framework).

* Google Search: sử dụng Google Custom Search API. Xem thêm tại [đây](http://hintdesk.com/c-how-to-use-google-custom-search-api/). Api được config để chỉ tìm kiếm kết quả trên trang [support của MS](https://support.microsoft.com/en-us). Kết quả tìm kiếm được hiển thị bằng HeroCard theo carousel, các thông tin được lấy về gồm Title, DisplayLink, Snippet, Link.

**Tìm hiểu kỹ hơn về Bot Framework tại [đây](http://docs.botframework.com/).**  
**Xem slide online tại [đây](https://sway.com/6ApyolUYm4tv76HA).**