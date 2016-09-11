#Giới thiệu về Messenger Platform của Facebook

##I. Giới thiệu chung
![F8](http://static.techtalk.vn/wp-content/uploads/2016/04/FacebookVideoTNW-796x410-696x358.jpg)
Tại sự kiện F8 của Facebook diễn ra vào ngày 12/04/2016, Mark Zuckerber đã giới thiệu và cho ra mắt chính thức chatbot API trên Messenger, với tên gọi Messenger Platform.

Messenger Platform cung cấp cho người phát triển, doanh nghiệp hay các công ty, cửa hàng, người kinh doanh lớn, vừa và nhỏ
triển khai chat bot tự động tương tác với các tùy biến phù hợp với từng khách hàng.

###Lợi ích của chat bot
Lợi ích của việc chat với bot so với việc bạn phải tự mình lên website / gọi điện / xài app để tra cứu thông tin là gì?

Thứ nhất, bot được áp dụng trực tiếp trong Facebook Messenger, một dịch vụ đang có đến 1 tỷ người dùng trên toàn thế giới và cũng đang có mặt trên một số lượng rất lớn thiết bị di động, cho dù đó là máy Android, iOS, Windows Phone hay gì đi nữa. Bot này không đòi hỏi bạn phải cài đặt bất kì phần mềm nào đặc biệt cả, vậy nên khả năng tiếp cận của nó là cực kì rộng lớn. Ngoài ra, bot của Messenger cũng hoạt động trên cả Facebook nền web nữa, tức là cả PC lẫn mobile đều có thể truy cập đến bot.

Thứ hai, bot tự động sẽ tiết kiệm thời gian chờ của người dùng trong việc chờ câu trả lời. Thông thường, khi bạn nhắn tin cho fanpage trên Facebook, bạn sẽ phải ngồi chờ người quản trị trang đó reply mà không biết chắc được chính xác là khi nào. Có fanpage trả lời trong chỉ vài phút, nhưng cũng có fanpage cả vài ngày mới phản hồi. Việc bot tự nhận biết và tự trả lời sẽ giúp khách hàng có được thông tin nhanh chóng hơn, từ đó làm họ cảm thấy hài lòng hơn, vui vẻ hơn và giữ chân khách hàng lại.

Thứ ba, bot của Facebook Messenger không chỉ đơn thuần trả lời cho bạn bằng những đoạn văn bản thô nhàm chán. Nó có thể gửi đến bạn những mẫu thông tin có hình ảnh sinh động, lại có cả link để mở ra xem hoặc nhấn các nút để bot tiếp tục gửi thêm thông tin cụ thể hơn. Bạn nhìn vào là cảm thấy thích thú và muốn click vào ngay. Với những mẫu thông tin phức tạp, chẳng hạn như khi lựa mẫu quần áo hoặc lựa laptop, bot có thể hỏi bạn thích màu nào, xong cho bạn lựa đến size, lựa tới cấu hình và các phụ kiện đi kèm. Khả năng này do lập trình viên của doanh nghiệp quyết định.
###Cách bắt đầu tương tác với chat bot
Như đã nói ở trên, chúng ta hoàn toàn có thể bắt đầu tìm và tạo một cuộc hội thoại để bắt đầu tương tác với chat bot thông qua ứng dụng Facebook Messenger được cài từ trước!

Facebook cũng đã phát triển Web Plugins để nhúng vào các trang web, giúp đưa người dùng đến ứng dụng Messenger trên mobile hay messenger.com nếu người dùng sử dụng PC.

Ngoài ra, chức năng Customer Matching giúp tăng người sử dụng thông qua việc tìm kiếm người dùng thông qua số điện thoại(thông tin khách hàng) nếu người dùng đó cũng sử dụng facebook. Khi đó một yêu cầu tương tác sẽ được gửi tới người dùng, nếu được chấp thuận cuộc hội thoại sẽ bắt đầu!
###Nội dung cuộc hội thoại
* Welcome Screen: khi người dùng bắt đầu tương tác, một lời chào được cài đặt từ trước sẽ hiển thị cho người dùng
![Welcom Screen](https://scontent-hkg3-1.xx.fbcdn.net/t39.2178-6/12995546_473451206187753_917419200_n.png)
<img src="https://scontent-hkg3-1.xx.fbcdn.net/t39.2178-6/12995546_473451206187753_917419200_n.png" width="360">
* Structured Templates: như đã nói ở trên, khi tương tác với người dùng, bot của Facebook Messenger không chỉ đơn thuần trả lời cho bạn bằng những đoạn văn bản thô nhàm chán. Nó có thể gửi đến bạn những mẫu thông tin có hình ảnh sinh động, lại có cả link để mở ra xem hoặc nhấn các nút để bot tiếp tục gửi thêm thông tin cụ thể hơn.
![Structured Templates](https://scontent-hkg3-1.xx.fbcdn.net/t39.2178-6/12679454_1026083487461743_881543663_n.png)
* User Controls: người dùng cũng hoàn toàn có thể kiểm soát cuộc hội thoại, chấp nhận hoặc từ chối tiếp tục nhận các tin nhắn, lời mời quảng cáo, tiếp thị.
![User Controls](https://scontent-hkg3-1.xx.fbcdn.net/t39.2178-6/12057143_198218393902993_755928037_n.png)

##II. Cách tạo 1 chat bot

###1. Tạo 1 Facebook App và Page
Bạn có thể tạo mới 1 Facebook App bằng cách vào Facebook Developer, tạo mới 1 Page hoặc sử dụng App và Page đã phát triển từ trước.
![Facebook app and Page](https://scontent-hkg3-1.xx.fbcdn.net/t39.2178-6/12995587_195576307494663_824949235_n.png)

###2. Cài đặt Webhook
Tại mục Webhook, chọn Setup Webhooks
![Webhook](https://scontent-hkg3-1.xx.fbcdn.net/t39.2178-6/13331609_660771177408445_306127577_n.png)
Điền link dẫn đến bot của bạn cũng như Verify Token(Dùng để xác minh webhook), chọn messages ở phần Subscription Fields, các quyền còn lại có thể chọn sau khi tìm hiểu thêm. Ấn Verify and Save để lưu, facebook sẽ gửi đến link chat bot của bạn 1 Get request để xác minh.
![Subcription Feilds](https://scontent-hkg3-1.xx.fbcdn.net/t39.2178-6/12057143_211110782612505_894181129_n.png)
Ở phần code chat bot, thêm đoạn code sau để xác minh webhook
`if (!empty($_REQUEST['hub_mode']) && $_REQUEST['hub_mode'] == 'subscribe' && $_REQUEST['hub_verify_token'] == (Verify Token điền ở trên)) {
    // Webhook setup request
    echo $_REQUEST['hub_challenge'];
}`