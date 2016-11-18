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

## Why should i write a bot?
> Conversational User Interface(CUI) -Giao diện người dùng bằng hội thoại đã xuất hiện.  
CUI hiện nay cho phép làm mọi thứ từ gọi taxi, thanh toán hóa đơn tiền điện hay gửi tiền cho một người bạn. Cortana, Siri, Google Now đã chứng minh giá trị cho hàng triệu người mỗi ngày, đặc biệt là trên các thiết bị di động, nơi CUI có thể tốt hơn GUI hoặc bổ sung cho nó.  
Bot đang nhanh chóng trở thành một phần không thể tách rời của trải nghiệm kỹ thuật số của mỗi người. Chúng tồn tại như một cách để người dùng tương tác với một dịch vụ hay ứng dụng như là một trang web hay một trải nghiệm di động.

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

## Reuse our project
### Requirement
* Bạn cần có tài khoản Microsoft, sử dụng nó để đang nhập vào Bot Framework và [Microsoft Azure](https://portal.azure.com)
* Cài đặt Visual Studio như đã hướng dẫn ở trên.
* Cài đặt Emulator và Skype để test bot.
* Cài đặt Sql Server của Microsoft

### Source code overview
* Mở file 'FAQ Bot.sln', chương trình Visual Studio khởi động và chạy FAQ Bot project.
* Phần xử lý của bot tập trung chủ yếu ở file FaqDialog.cs
* Bot Configure: 
File Web.config chứa các thành phần cần config của bot. </br>
Quan trọng ở phần <appSettings>, bạn cần điền BotId, MicrosoftAppId, MicrosoftAppPassword. Giá trị của chúng mặc định là null, sau khi bạn register bot của bạn lên Bot Directory, các giá trị đó sẽ được cấp cho bạn.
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

* Google Search: sử dụng Google Custom Search API. Xem thêm tại [đây](http://hintdesk.com/c-how-to-use-google-custom-search-api/)

**Tìm hiểu kỹ hơn về Bot Framework tại [đây](http://docs.botframework.com/).**  
**Xem slide online tại [đây](https://sway.com/6ApyolUYm4tv76HA).**