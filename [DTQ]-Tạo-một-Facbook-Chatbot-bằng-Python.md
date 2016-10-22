# Hướng dẫn tạo một Facebook Messenger Chatbot  
![image_title](https://blog.hartleybrody.com/wp-content/uploads/2016/06/facebook-chatbot.png)
 
Trong hướng dẫn này, chúng tôi sẽ chỉ cho bạn các làm một Facebook Messenger Chat Bot bằng ngôn ngữ python. Chúng ta sẽ dùng Flask để bắt một số yêu cầu cơ bản từ trang web, và chúng ta sẽ triển khai ứng dụng lên Heroku.  
Bắt đầu thôi nào!  
## Bước #1: Tạo một Working Webhook Endpoint
Chúng ta sẽ gửi và nhận tin nhắn được, nhưng trước tiên bạn cần phải có một thiết bị đầu cuối trả về mã 200 và lặp lại một số thông tin để xác minh con bot của bạn với Facebook.  
![](https://blog.hartleybrody.com/wp-content/uploads/2016/06/fb-chat-bot-github-1024x533.png)
 
Đầu tiên, bạn lấy dự án trên [Github](https://github.com/hartleybrody/fb-messenger-bot) về máy:  
$ git clone git@github.com:hartleybrody/fb-messenger-bot.git  
Sau đó, chuyển vào trong thư mục mà bạn vừa lấy về và cài đặt các phần phụ thuộc của python:  
$ mkvirtualenv test-bot  
$ pip install -r requirements.txt  
Để đơn giản, chúng ta sẽ triển khai nó ở Heroku, nhưng bạn còn có thể trển khai lên bất kì máy chủ nào mà bạn có thể truy cập  
Giả sử rằng bạn đã cài đặt thành công [Heroky_CLI_Toolbelt](https://toolbelt.heroku.com/) rồi, bạn có thể chạy  
$ heroku create  
để có được cài đặt ứng dụng mới của bạn.  
Để xác minh rằng Heroku có thể chạy cục bộ trên máy tính của bạn, khởi động máy chủ địa phương của bạn với:
$ heroku local  
Sau đó, mở trình duyệt của bạn lên, vào trang http://localhost:5000/ và bạn sẽ thấy “Hello world”.  
  
![](https://blog.hartleybrody.com/wp-content/uploads/2016/06/localhost-1024x628.png)
   

Đóng máy chủ địa phương bằng cách nhấn Ctrl+C.  
Triển khai thiết bị đầu cuối này đến Heroku  
$ git push heroku master  
Và mở nó trong trình duyệt  
$ heroku open  
Bây giờ bạn đã có một liên kết Webhook hoạt động mà bạn có thể sử dụng để thiết lập bot. Hãy chắc chắn rằng bạn lấy đầy đủ các liên kết https://*.herokuapp.com từ trình duyệt vì chúng ta sẽ sử dụng nó.  
## Bước #2: Tạo một trang trên Facebook 
Nếu bạn chưa có một trang nào cả, bạn cần vào liên kết create a Facebook Page. Trang Facebook là chứng thực cho bot của bạn, bao gồm tên và hình ảnh xuất hiện khi có ai đó trò chuyện với nó trong Facebook Messenger.
Để trò chuyện với bot, mọi người cần vào trang mà bạn đã tạo ra để nói chuyện với nó.  
  
## Bước #3: Tạo một ứng dụng Facebook  
Vào trang Facebook Developer’s Quickstart Page và chọn “Skip and Create App ID” ở phía phải trên của trang web. Sau đó tạo một ứng dụng Facebook mới cho bot của bạn và đặt tên, phân loại hay là thư điện tử cho ứng dụng đó.  
  
![](https://blog.hartleybrody.com/wp-content/uploads/2016/06/create-fb-app-1024x604.png)  
  
 
Bạn sẽ thấy ID của ứng dụng mới ở phía phải trên ở trang tiếp theo. Kéo xuống và nhấn “Get Started” bên cạnh Messenger.  

  
 ![](https://blog.hartleybrody.com/wp-content/uploads/2016/06/setup-fb-messenger-app-1024x613.png)  
    

## Bước #4: Cài đặt ứng dụng nhắn tin của bạn  
Bây giờ bạn đang ở trong cài đặt ứng dụng Facebook trong Messenger. Bạn sẽ cần một số thứ để kết nối bot với thiết bị đầu cuối Heroku mà chúng ta đã cài đặt ở trên.  
### Sinh một mã truy cập trang
Dùng trang mà chúng ta đã tạo trước đó, nhấn qua các dòng chính và bạn sẽ nhận được một mã truy cập trang cho ứng dụng của bạn.   
  
![](https://blog.hartleybrody.com/wp-content/uploads/2016/06/page-access-token-generation-1024x346.png)
  
Nhấp vào “Page Access Token” để sao chép nó vào bộ nhớ đệm. Bạn sẽ cần để cài đặt nó như biến môi trường cho ứng dụng Heroku của bạn. Ở trong cửa sổ dòng lệnh, cùng thư mục với nơi mà bạn đã để ứng dụng, chạy câu lênh:  
$ heroku config:add PAGE_ACCESS_TOKEN=$your_page_token_here  
Mã truy cập này sẽ được dùng để xác thực cho các yêu cầu của bạn khi mà bạn cố gắng để gửi một tin nhắn và trả lời tới một ai đó.  
### Cài đặt Webhook
Khi cài đặt Webhook của bạn, bạn sẽ cần một số thông tin:  
  
 ![](https://blog.hartleybrody.com/wp-content/uploads/2016/06/setup-webhook-annotated-1024x491.png)
  

•	**Callback URL** – là liên kết Heroku (hoặc là cái khác) mà ta đã cài đặt trước đó.  
•	**Verification Token** – Một giá trị bí mật mà sẽ gửi lên cho bot của bạn để xác minh yêu cầu đó được gửi từ Facebook. Bất kì cái giá trị nào bạn cài đặt ở đây, đảm bảo rang bạn thêm nó vào biến môi trường của Heroku bằng cách:  
	$ heroku config:add VERIFY_TOKEN=$your_verification_token_here  
•	**Subscription Fields** – cái này nói cho Facebook biết sự kiện tin nhắn nào mà bạn quan tâm và muốn nó thông báo cho Webhook của bạn biết. Nếu bạn không chắc chắn thì hãy bắt đầu với “messages,”.  
Sau khi bạn cấu hình xong Webhook, bạn sẽ cần đăng kí với trang riêng mà bạn muốn nhận thông báo từ đó. 
  
![](https://blog.hartleybrody.com/wp-content/uploads/2016/06/subscribe-to-page-1024x352.png) 
  
Bạn đã nhận được Mã truy cập trang  và cài đặt xong webhook, hãy chắc chắn rằng bạn đã cấu hình đúng giá trị **PAGE_ACCESS_TOKEN** và **VERIFY_TOKEN** trong ứng dụng Heroku của bạn.   
## Bước #5: Bắt đầu trò chuyện với bot của bạn
Truy cập vào trang Facebook mà bạn tạo và nhấn vào Tin nhắn bên cạnh nút Thích ở phía trên của trang. Nó sẽ mở ra một cửa sổ tin nhắn với trang của bạn. 
  
  

![](https://blog.hartleybrody.com/wp-content/uploads/2016/06/fb-page-chat-bot-1024x668.png)
  
  






Bắt đầu trò chuyện và bot sẽ trả lời tự động với bạn !  
Để xem những gì đang diễn ra, kiểm tra các thông tin hoạt động của ứng dụng:   
$ heroku logs -t  
Bạn nên xem dữ liệu POST mà Facebook đang gửi cho thiết bị đầu cuối khi mà một tin nhắn được gửi đến bot của bạn.  
Dưới đây là một ví dụ JSON POST mà tôi nhận được khi tôi gửi “does this work?” tới bot của tôi  
        {  
            "object":"page",  
            "entry":[  
                {  
                    "messaging":[  
                        {  
                            "message":{  
                                "text":"does this work?",  
                                "seq":20,  
                                "mid":"mid.1466015596912:7348aba4de4cfddf91"  
                            },  
                            "timestamp":1466015596919,  
                            "sender":{  
                                "id":"885721401551027"  
                            },  
                            "recipient":{  
                                "id":"260317677677806"  
                            }  
                        }  
                    ],  
                    "time":1466015596947,  
                    "id":"260317677677806"  
                }  
            ]  
        }  
Mặc định, bot phản hồi mọi thứ với “got it, thanks!”  
  
## Bước #6: Chỉnh sửa hành vi của bot  
Đây là bước mà ta bắt đầu lập trình  
Thực ra chỉ có 2 phần đó là: gửi và nhận tin nhắn.
### Nhận tin nhắn:  
Ta bắt các tin nhắn tới [tại dòng 24 trong tệp 'app.py'](https://github.com/hartleybrody/fb-messenger-bot/blob/master/app.py#L24).
Đầu tiên chúng ta tải trong dữ liệu JSON POST được gửi tới Webhook từ Facebook khi mà một tin nhắn được thiết lập sẵn, thông thường là khi một ai đó sẽ gửi tin nhắn cho trang của ta.
Sau đó ta lặp lại cho mỗi thực thể - theo kinh nghiệm cá nhân, chỉ có một thực thể được gửi đến webhook tại cùng một thời điểm.  
Trong **Bước #4**, ta đã nói với Facebook rằng tin nhắn được nhập vào thì chúng ta muốn Facebook thông báo tới Webhook. Nếu mà bạn theo dõi thiết bị của tôi ở trên thì thiết bị đầu cuối chỉ nhận sự kiện tin nhắn, nhưng chúng ta còn có thể nhận được xác nhận đã gửi thành công nữa.  
Sự kiện nhận tin sẽ hữu dụng nhất cho hầu hết các ứng dụng, có nghĩa là ai đó đã gửi tin nhắn đến cho trang của bạn.
###Gửi tin nhắn  
Để gửi một tin nhắn văn bản đơn giản, bạn chỉ cần 2 điều:  
•	Facebook ID của người nhận  
•	Tin nhắn mà bạn muốn gửi đi  
Tôi đã tạo một hàm gửi tin nhắn đơn giản send_message() sử dụng Facebook API.  
Nhớ rằng yêu cầu được chứng thực bằng giá trị PAGE_ACCESS_TOKEN mà ta đã cài ở **Bước #4**. 
Có nhiều loại tin nhắn phức tạp mà bạn có thể gửi, bao gồm cả hình ảnh hay là các phím bấm. Xem chi tiết tại đây.
## Bước #7: Đệ trình ứng dụng của bạn để được đánh giá  
Trong khi bạn đang thử nghiệm bot của bạn, chỉ có bạn và các quản trị viên trang khác có thể nhắn tin với bot trực tiếp. Bạn phải trải qua một quá trình xem xét trước khi bot của bạn được công khai và sẵn sàng trò chuyện với bất kì ai.
Facebook rất kỹ lưỡng trong quá trình xem xét của họ, và với rất nhiều lý do chính đáng. Các đoạn mã cho một bot chạy trên máy chủ của bạn và có thể thay đổi bất cứ lúc nào mà Facebook không hề biết.
Họ đang cố gắng để đảm bảo rằng bạn là một lập trình viên tốt, có tâm, tức là không phải nộp một ứng dụng giả đơn giản để có được phê duyệt hay chỉ để xem nó như là bot vớ vấn không có tác dụng gì.  
Rõ ràng, Facebook vẫn có thể thu hồi thẻ truy cập API của bạn nếu bạn làm những điều đó, nhưng họ không muốn có bất kỳ sự lạm dụng trên nền tảng Messenger.  
Quay trở lại trang cài đặt ứng dụng Messenger của bạn mà chúng ta sử dụng trong **Bước #4** cuộn xuống "App Review for Messenger" và nhấp vào "Request Permissions" 

  

![](https://blog.hartleybrody.com/wp-content/uploads/2016/06/chat-bot-approval-1024x556.png)
  



Yêu cầu những cấp phép cần thiết, sau đó bạn sẽ được đưa đến trang “Review Status”. Trang này yêu cầu rất nhiều thông tin để chắc chắn rằng các nhà phát triển không lạm dụng các nền tảng.   
Nó yêu cầu bạn phải:  
•	Xác minh rằng bạn đã đọc và đồng ý chính sách và hướng dẫn của họ  
•	Hứa rằng bạn sẽ không tham gia vào các tin nhắn không được yêu cầu hay là các tin nhắn ngoài luồng  
•	Mô tả cách mà bạn tương tác với người dùng như thế nào thông qua bot  
•	Cung cấp cho người dùng thử tương tác với bot của bạn  
•	Tải lên một số hình ảnh mà bạn tương tác với bot thông qua Messenger  
•	Bạn có một chính sách bảo mật  
•	Xác nhận rằng bạn đang đặt kì vọng với người dùng và cải thiện bot của bạn  

