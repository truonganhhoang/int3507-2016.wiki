#Giới thiệu về Messenger Platform của Facebook

##I. Giới thiệu chung
![F8](http://static.techtalk.vn/wp-content/uploads/2016/04/FacebookVideoTNW-796x410.jpg)
Tại sự kiện F8 của Facebook diễn ra vào ngày 12/04/2016, Mark Zuckerber đã giới thiệu và cho ra mắt chính thức chatbot API trên Messenger, với tên gọi Messenger Platform.

Messenger Platform cung cấp cho người phát triển, doanh nghiệp hay các công ty, cửa hàng, người kinh doanh lớn, vừa và nhỏ
triển khai chat bot tự động tương tác với các tùy biến phù hợp với từng khách hàng.

###1. Lợi ích của chat bot
Lợi ích của việc chat với bot so với việc bạn phải tự mình lên website / gọi điện / xài app để tra cứu thông tin là gì?

Thứ nhất, bot được áp dụng trực tiếp trong Facebook Messenger, một dịch vụ đang có đến 1 tỷ người dùng trên toàn thế giới và cũng đang có mặt trên một số lượng rất lớn thiết bị di động, cho dù đó là máy Android, iOS, Windows Phone hay gì đi nữa. Bot này không đòi hỏi bạn phải cài đặt bất kì phần mềm nào đặc biệt cả, vậy nên khả năng tiếp cận của nó là cực kì rộng lớn. Ngoài ra, bot của Messenger cũng hoạt động trên cả Facebook nền web nữa, tức là cả PC lẫn mobile đều có thể truy cập đến bot.

Thứ hai, bot tự động sẽ tiết kiệm thời gian chờ của người dùng trong việc chờ câu trả lời. Thông thường, khi bạn nhắn tin cho fanpage trên Facebook, bạn sẽ phải ngồi chờ người quản trị trang đó reply mà không biết chắc được chính xác là khi nào. Có fanpage trả lời trong chỉ vài phút, nhưng cũng có fanpage cả vài ngày mới phản hồi. Việc bot tự nhận biết và tự trả lời sẽ giúp khách hàng có được thông tin nhanh chóng hơn, từ đó làm họ cảm thấy hài lòng hơn, vui vẻ hơn và giữ chân khách hàng lại.

Thứ ba, bot của Facebook Messenger không chỉ đơn thuần trả lời cho bạn bằng những đoạn văn bản thô nhàm chán. Nó có thể gửi đến bạn những mẫu thông tin có hình ảnh sinh động, lại có cả link để mở ra xem hoặc nhấn các nút để bot tiếp tục gửi thêm thông tin cụ thể hơn. Bạn nhìn vào là cảm thấy thích thú và muốn click vào ngay. Với những mẫu thông tin phức tạp, chẳng hạn như khi lựa mẫu quần áo hoặc lựa laptop, bot có thể hỏi bạn thích màu nào, xong cho bạn lựa đến size, lựa tới cấu hình và các phụ kiện đi kèm. Khả năng này do lập trình viên của doanh nghiệp quyết định.
###2. Cách bắt đầu tương tác với chat bot
Như đã nói ở trên, chúng ta hoàn toàn có thể bắt đầu tìm và tạo một cuộc hội thoại để bắt đầu tương tác với chat bot thông qua ứng dụng Facebook Messenger được cài từ trước!

Facebook cũng đã phát triển Web Plugins để nhúng vào các trang web, giúp đưa người dùng đến ứng dụng Messenger trên mobile hay messenger.com nếu người dùng sử dụng PC.

Ngoài ra, chức năng Customer Matching giúp tăng người sử dụng thông qua việc tìm kiếm người dùng thông qua số điện thoại(thông tin khách hàng) nếu người dùng đó cũng sử dụng facebook. Khi đó một yêu cầu tương tác sẽ được gửi tới người dùng, nếu được chấp thuận cuộc hội thoại sẽ bắt đầu!
###3. Nội dung cuộc hội thoại
* Welcome Screen: khi người dùng bắt đầu tương tác, một lời chào được cài đặt từ trước sẽ hiển thị cho người dùng.

<img src="https://scontent-hkg3-1.xx.fbcdn.net/t39.2178-6/12995546_473451206187753_917419200_n.png" width="360" align="center">
* Structured Templates: như đã nói ở trên, khi tương tác với người dùng, bot của Facebook Messenger không chỉ đơn thuần trả lời cho bạn bằng những đoạn văn bản thô nhàm chán. Nó có thể gửi đến bạn những mẫu thông tin có hình ảnh sinh động, lại có cả link để mở ra xem hoặc nhấn các nút để bot tiếp tục gửi thêm thông tin cụ thể hơn. [Chi tiet](https://developers.facebook.com/docs/messenger-platform/send-api-reference/templates)
![Structured Templates](https://scontent-hkg3-1.xx.fbcdn.net/t39.2178-6/12679454_1026083487461743_881543663_n.png)
* User Controls: người dùng cũng hoàn toàn có thể kiểm soát cuộc hội thoại, chấp nhận hoặc từ chối tiếp tục nhận các tin nhắn, lời mời quảng cáo, tiếp thị.
<img src="https://scontent-hkg3-1.xx.fbcdn.net/t39.2178-6/12057143_198218393902993_755928037_n.png" width="720" align="center">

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

###3. Lấy Page Access Token
Ở mục Token Generate, chọn Page của bạn để tạo 1 Page Access Token giúp Graph API của facebook cho phép bot bạn gửi tin nhắn với tư cách Page. Copy và dán vào code của bạn.
![Page access token](https://scontent-hkg3-1.xx.fbcdn.net/t39.2178-6/12995543_1164810200226522_2093336718_n.png)
###4. Đăng ký App cho Page (Subscribe the App to the Page)
Ở mục Webhooks, bạn sẽ phải chọn để đăng ký webhook cho Page của bạn. Như vậy, bạn đã hoàn thành cơ bản đăng ký chat bot của bạn với Facebook, phần còn lại là tùy biến chat bot của mình!
![Subcribe](https://scontent-hkg3-1.xx.fbcdn.net/t39.2178-6/13421551_1702530599996541_471321650_n.png)
###5. Nhận tin nhắn
Khi người dùng gửi tin nhắn đến chat bot của bạn, Facebook sẽ gửi về chat bot của bạn 1 file JSON.

Ví dụ tin nhắn thông thường:
`{
  "sender":{
    "id":"USER_ID"
  },
  "recipient":{
    "id":"PAGE_ID"
  },
  "timestamp":1458692752478,
  "message":{
    "mid":"mid.1457764197618:41d102a3e1ae206a38",
    "seq":73,
    "text":"hello, world!",
    "quick_reply": {
      "payload": "DEVELOPER_DEFINED_PAYLOAD"
    }
  }
}`

Từ đó, bạn sẽ phân tích nội dung người dùng để có thể tương tác phù hợp!

###6. Gửi tin nhắn
Như đã nói ở trên, tùy theo việc phân tích nội dung nhắn của người dùng, bạn có thể tạo ra trả lời phù hợp. Sau đó bạn sẽ phải gửi 1 file JSON có chứa nội dung tin nhắn và người nhận cho Facebook Graph API để tương lại với người dùng.

Ví dụ 1 tin nhắn văn:

`{
  "recipient":{
  	"id":"USER_ID"
  },
  "message":{
  	"text":"hello, world!"
  }
}` 

gửi đến 

`https://graph.facebook.com/v2.6/me/messages?access_token=PAGE_ACCESS_TOKEN`

Để tùy chọn các tin nhắn với dạng khác như Hình ảnh, nút bấm tương tác, bạn có thể xem thêm tại https://developers.facebook.com/docs/messenger-platform/send-api-reference

##III. Khả năng ứng dụng
###1. Tiềm năng của bot Messenger Platform
Chú bot này được cho là sẽ thay đổi hoàn toàn cách mà người dùng tương tác với các dịch vụ online, đặc biệt là trong mảng hỗ trợ khách hàng. Thay vì phải tự mình truy cập vào các website hay phải gọi điện hỏi doanh nghiệp, thông tin sẽ được trả về cho khách trong vài giây đồng hồ với lượng thông tin chính xác và phong phú, không phụ thuộc thời gian, biên giới hay múi giờ gì cả. Như mình đã nói ở trên, việc này giúp khách hàng tiết kiệm được thời gian nhiều hơn, họ sẽ cảm thấy hài lòng hơn và vui vẻ hơn, xác suất quay trở lại mua hàng của doanh nghiệp cũng lớn hơn.

Điều này không chỉ đúng với những doanh nghiệp lớn cỡ quốc tế, ngay cả những cửa hàng nhỏ lẻ hay cá nhân bán hàng trên mạng đều có thể tận dụng nó để làm người dùng cảm thấy thích thú hơn với sản phẩm của họ. Mấy bạn bán mỹ phẩm hoàn toàn có thể làm ra con bot hỏi người dùng về tố chất da ra sao, phong cách trang điểm là gì, muốn đậm hay muốn nhạt, rồi đưa ra câu trả lời tức thì. Khi đó, bạn có thể trả lời cho cả nghìn khách hàng cùng lúc, không phải để người nào chờ đợi như lúc bạn reply thủ công cho từng người.

Với những doanh nghiệp nào không kinh doanh sản phẩm vật lý và kinh doanh dịch vụ thì Messenger Platform cũng là một cách để tiếp cận với khách hàng ngon lành hơn. Booking.com, Agoda có thể dùng bot để giúp người dùng biết khách sạn X nào đó có phòng trống từ ngày 29 tháng 4 đến 1 tháng 5 hay không. Các hãng hàng không có thể giúp bạn biết chuyến bay VN6969 có bị trễ giờ hay không, máy bay đó là loại máy bay nào, cổng ra máy bay là cổng nào, nhà ga nào. Một doanh nghiệp sức khỏe hay một bệnh viện có thể xài bot để hỏi người dùng vài thông số cơ bản về sức khỏe, về huyết áp, đường máu của bệnh nhân để trợ giúp trong quá trình điều trị, bệnh nhân không cần phải gọi điện báo cáo cho bác sĩ mỗi ngày nữa.

Chung quy lại, bot có thể được xài như một cách để tiếp cận người dùng hiệu quả hơn, nhanh hơn, dễ hơn và vui vẻ hơn bao giờ hết nhờ vào lượng user cực lớn của Facebook Messenger và con số này đang không ngừng gia tăng. Tất cả đều sẽ phục vụ cho mục tiêu phát triển mối quan hệ với khách hàng và khuyến khích họ tiếp tục sử dụng dịch vụ / sản phẩm của các doanh nghiệp.

###2. So với các "trợ lý cá nhân"
Nghe qua thì Facebook Messenger bot có vẻ giống với Siri, Google Voice Search hay Cortana, cũng là lấy thông tin truy vấn từ người dùng rồi trả về kết quả. Tuy nhiên, Messenger bot rất khác ở chỗ nó có thể áp dụng cho từng doanh nghiệp, từ lớn đến nhỏ, và không đòi hỏi phải viết tích hợp gì nhiều. Các doanh nghiệp có thể xài sẵn hạ tầng và các hàm lập trình của mình để đưa kết quả cho bot. Kết quả đưa về khi đó cũng rất khác nhau cho từng doanh nghiệp một.

Trong khi đó, Siri, Google Voice Search hay Cortana thì chỉ tìm kiếm ở mức độ chung chung hơn và thông tin cũng thường chỉ áp dụng cho những doanh nghiệp lớn có mức độ tích hợp thông tin cao. Ví dụ, bạn mua hàng từ các store lớn như Google Play hay Amazon thì bạn có thể hỏi Siri và Cortana về món hàng của bạn đang ở đâu, chứ bạn mua của một cửa hàng bé bé tại Việt Nam thì các trợ lý ảo đều chịu thua hết do thiếu sự tích hợp thông tin. Tương tự, nếu bạn hỏi Siri hay Cortana rằng cửa hàng nón còn mẫu mã bạn thích hay không thì nhiều khả năng là kết quả trả về cũng không đúng như bạn muốn.

Thực chất thì Siri, Google Search và Cortana có chức năng lấy thông tin từ những app khác bạn đã cài trong máy. Vấn đề là nếu bạn không cài app thì thông tin sẽ không thể trả về cho bạn bởi các trợ lý ảo không biết tìm kiếm ở chỗ nào. Trong khi đó, bot của Messenger chẳng đòi bạn cài phần mềm nào thêm hết, cực kì tiện dụng cho mọi người dùng già trẻ bé lớn.

Ứng dụng nhắn tin LINE từ khá lâu cũng đã có vụ tích hợp này, tuy nhiên hạn chế của LINE cũng như các nền tảng bot khác nằm ở chỗ dịch vụ của họ không lớn mạnh như Messenger, không có nhiều người dùng bằng. Tính năng bot của các dịch vụ chat kia có thể hơn, nhưng chính sự tiện lợi và có sẵn app Messenger trên rất nhiều máy là điểm sẽ giúp Messenger phát triển nhanh và lớn hơn so với những đối thủ của mình.

###3. Hạn chế
Hiện tại, hạn chế lớn nhất mà ở Messenger bot đó là khả năng xử lý ngôn ngữ. Với con bot mà mình viết ra, bạn sẽ phải viết câu có chứa một số cụm từ nhất định như "help", "thời tiết" thì nó mới hiểu và trả về kết quả, còn nếu bạn chỉ nói chung chung thì nó không thể hiểu. Kĩ thuật xử lý ngôn ngữ tự nhiên (NLP) từ trước đến nay chưa bao giờ là một thứ dễ dàng, tới cả Google, Microsoft, Apple cũng vẫn đang tích cực nghiên cứu, thử nghiệm và để cho trí tuệ nhân tạo học hỏi câu chữ của người dùng một cách liên tục. Cách mà con người nói chuyện với nhau cũng vậy, nó là thứ rất phức tạp mà đôi khi người ta vẫn hiểu lầm nhau thì làm sao máy có thể biết chính xác 100% bạn muốn gì.

Chuyện này càng khó khăn hơn với tiếng Việt vì sự phức tạp trong âm tiết, cách cấu tạo câu từ hay cách mà người ta biểu cảm. Mình chưa thấy Facebook đưa ra bất kì công cụ nào để hỗ trợ lập trình viên xử lý vấn đề này, ngay cả với tiếng Anh. Để cho bạn thêm thông tin thì hiện tại Siri, Cortana đều chưa hỗ trợ ra lệnh tiếng Việt, Google Voice thì có nhưng cũng chỉ ở mức cơ bản.

Hạn chế thứ hai đó là bạn không nắm được cảm xúc của khách hàng khi họ đang chat qua con bot. Câu chữ của bạn không thể diễn tả hết được sắc thái của bạn so với việc gặp trực tiếp, lúc đó bạn còn có ngôn ngữ cơ thể, nét mặt, giọng nói để bộc lộ về vấn đề. Với các bạn bán hàng hay kinh doanh thì cảm xúc của khách hàng cũng là thứ rất quan trọng, rất nhiều tình huống cảm xúc này sẽ ảnh hưởng đến các quyết định kế tiếp của cả doanh nghiệp. Trong tương lai có thể bot sẽ nhận dạng được tiếng nói hay gì đó nhưng hiện tại thì chưa.

##IV. Kết luận
Chatting bằng bot không phải là mới với các doanh nghiệp, thậm chí còn càng ngày còn phổ biến hơn. Michael Richardson, đồng sáng lập và CEO của Urban Airship (một trong những công ty phát triển bot nổi danh) cho thêm ý kiến:
> Chatbot mở ra một kênh tiếp cận mới cho các doanh nghiệp, đây có thể là một sự kiện trọng đại không kém push notification của các app platforms. Qua kênh này, doanh nghiệp có thể phục vụ nhều khách hàng hơn với phương thức tương tác ngày càng tiếp kiệm và thân thiện. Và đây là điều cần có nếu bạn muốn có cái nhìn sâu sắc hơn về doanh nghiệp của mình, từ đó cung cấp trải nghiệm khách hàng tuyệt vời hơn.

Facebook Messenger Platform là một nền tảng rất có tiềm năng. Tuy khó có thể thay đổi hoàn toàn cách tương tác giữa người mua và người bán, nhưng ít nhất, Messenger Platform sẽ giúp người dùng tiết kiệm được thời gian, doanh nghiệp thì có thêm được sự hài lòng từ người dùng, Facebook thì có thêm thứ để giữ người dùng lại với mình và theo thời gian Facebook có thể học hỏi được thói quen, sở thích của bạn để bán quảng cáo hiệu quả hơn. Messenger Platform vẫn đang trong giai đoạn beta, vẫn còn một con đường rất dài ở phía trước để xem thử kết quả của con bot này sẽ ra sao.

**Nguồn tài liệu tham khảo và sử dụng:**

[Messenger Platform](https://developers.facebook.com/docs/messenger-platform/)

[TechTalk - Facebook chính thức ra mắt Messenger Platform chatbot API cho developer](http://techtalk.vn/facebook-chinh-thuc-ra-mat-messenger-platform-chatbot-api-cho-developer.html)

[TinhTe - Dùng thử Messenger chat bot và chia sẻ về tiềm năng của việc reply tự động](https://tinhte.vn/threads/dung-thu-messenger-chat-bot-va-chia-se-ve-tiem-nang-cua-viec-reply-tu-dong.2571305/)