#  Tìm hiểu chung về ANE – Adobe Native Extension
## I.	Định nghĩa
- Native Extensions for Adobe AIR là các thư viện có chứa native code cùng với một ActionScript API. An AIR Native Extension (ANE) là một tệp có phần mở rộng là "ane". Tệp này chứa tất cả các thư viện bản địa và tác vụ được thực hiện bởi phần mở rộng này. Bạn không cần truy cập vào một tệp SWC riêng hoặc mã nguồn để có thể sử dụng ANE.
- A Native Extension là sự kết hợp của:
	+ ActionScript classes.
	+ Native code.
>Tuy nhiên với tư cách nhà phát triển ứng dụng AIR sử dụng một phần mở rộng gốc, bạn chỉ cần làm việc với các lớp ActionScript.

- Native Extensions hữu ích trong các tình huống sau:
	+ Thực hiện mã nguồn gốc cung cấp truy cập vào các tính năng nền tảng cụ thể. Các tính năng cụ thể nền tảng này không có sẵn trong các lớp ActionScript được xây dựng và không thể thực hiện trong các lớp ActionScript dành riêng cho ứng dụng. Việc triển khai mã nguồn gốc có thể cung cấp các chức năng như vậy vì nó có quyền truy cập phần cứng và phần mềm cụ thể dành riêng cho thiết bị
	+ Việc triển khai mã nguồn gốc đôi khi có thể nhanh hơn việc thực hiện chỉ sử dụng ActionScript
	+ Việc triển khai mã nguồn gốc có thể cung cấp truy cập ActionScript cho mã nguồn gốc kế thừa
- Một số ví dụ về tiện ích gốc có trong Trung tâm phát triển của Adobe. Ví dụ: một phần mở rộng gốc cung cấp các ứng dụng AIR truy cập vào tính năng rung của Android ( bài thực hành của nhóm).
- Một cách dễ hiểu: 

![](http://www.mediafire.com/convkey/5eed/yi4fkwilr5t7n8uzg.jpg)

## II. Lý do sử dụng
- Native code implementation cho phép truy cập các tính năng riêng của thiết bị. Các tính năng này không có trong các lớp sẵn có của ActionScript. 
- Native code implementation đôi khi có thể nhanh hơn việc chỉ sử dụng ActionScript
-  Cho phép sử dụng lại các thư viện sẵn có của native
-  AIR apps có thể tăng thêm chức năng bằng cách sử dụng các tiện ích mở rộng Native AIR.
-  Native extensions là các thư viện mã bổ sung có chứa mã gốc bao bọc bằng một API ActionScript cho phép các nhà phát triển truy cập các tính năng gốc không có ích trong AIR như Apple Game Center hoặc Google Cloud Messaging.
-  Native extensions  có thể được phát triển bởi bất cứ ai sử dụng các công cụ công khai, một số được phân phối miễn phí hoặc thậm chí là mã nguồn mở, trong khi một số khác được bán thương mại.
-  Native extensions  có thể được lập trình bằng ngôn ngữ native trên mỗi nền tảng, cho phép truy cập vào bộ API nền tảng đầy đủ do nhà phát triển cung cấp (C++ for Windows, Java for Android, Objective-C for iOS).
- Các thiết bị hỗ trợ, bắt đầu trong AIR 3, bạn có thể sử dụng tiện ích gốc trong các ứng dụng cho các thiết bị sau:
	+ Thiết bị Android, bắt đầu với Android 2.2
	+ Thiết bị iOS, bắt đầu với iOS 4.0
	+ Trình mô phỏng iOS, bắt đầu với AIR 3.3
	+ Blackberry PlayBook
	+ Các thiết bị máy tính để bàn Windows hỗ trợ AIR 3.0
	+ Các thiết bị máy tính để bàn Mac OS X hỗ trợ AIR 3.0
- Để tạo một gói ứng dụng Android, tệp ANE phải bao gồm nền tảng Android-ARM. Ngoài ra, tệp ANE phải bao gồm nền tảng mặc định và ít nhất một nền tảng khác.
- Để tạo một gói ứng dụng iOS, tệp ANE phải bao gồm nền tảng iPhone-ARM. Ngoài ra, tệp ANE phải bao gồm nền tảng mặc định và ít nhất một nền tảng khác.
- Để tạo một gói ứng dụng Trình mô phỏng iOS, tệp ANE phải bao gồm nền tảng iPhone-x86.
- Để tạo một gói ứng dụng Mac OS X, tệp ANE phải bao gồm nền tảng MacOS-x86. Ngoài ra, tệp ANE phải bao gồm nền tảng mặc định và ít nhất một nền tảng khác.
- Để tạo một gói ứng dụng Windows, tệp ANE phải bao gồm nền tảng Windows-x86. Ngoài ra, tệp ANE phải bao gồm nền tảng mặc định và ít nhất một nền tảng khác.

- Thông thường, cùng một tiện ích gốc sẽ nhắm mục tiêu nhiều nền tảng. Tệp ANE của tiện ích chứa ActionScript và các thư viện riêng cho từng nền tảng được hỗ trợ. Thông thường, các thư viện ActionScript có cùng một giao diện công cộng cho tất cả các nền tảng. Các thư viện bản địa là nhất thiết phải khác nhau. Đôi khi một tiện ích gốc hỗ trợ nền tảng mặc định. Triển khai nền tảng mặc định chỉ có mã ActionScript, nhưng không có mã gốc. Nếu bạn đóng gói một ứng dụng cho nền tảng mà tiện ích mở rộng không hỗ trợ cụ thể, ứng dụng sẽ sử dụng triển khai mặc định khi nó được thực hiện. Ví dụ: hãy xem xét tiện ích mở rộng cung cấp tính năng chỉ áp dụng cho thiết bị di động. Phần mở rộng cũng có thể cung cấp một cài đặt mặc định mà một ứng dụng máy tính để bàn có thể sử dụng để mô phỏng tính năng này.

- Cấu trúc của native extension
   AIR cho phép extension:
	+ Gọi các hàm viết trong native code từ ActionScript
	+ Chia sẻ dữ liệu giữa ActionScript và native code
	+ Gửi các events từ native code tới ActionScript (chỗ này đúng ra là dùng từ dispatch events)
 ![](http://www.mediafire.com/convkey/3bce/zbm55z4p4zugx56zg.jpg)
- Ngôn ngữ sử dụng cho native code
Adobe AIR cung cấp các APIs cho phép native code giao tiếp với các class của ActionScript. Các APIs bao gồm C API và Java API
Khi giao tiếp với các class của ActionScript, native code chỉ được sử dụng 1 trong 2 API trên, tuy nhiên những phần còn lại của native code thì không bắt buộc phải sử dụng cùng ngôn ngữ với ngôn ngữ của APIs.
## III. Các bước thực hiện
Bước 1. Định nghĩa các phương thức và thuộc tính của ActionScript extension classes

Bước 2. Code phần ActionScript
 ![](http://www.mediafire.com/convkey/fc26/70z8ha2o8ebajonzg.jpg)
Bước 3. Code phần native
![](http://www.mediafire.com/convkey/58de/4d2lfbgmo5kufvyzg.jpg)
Bước 4. Build phần ActionScript và native, tạo file extension descriptor, đóng gói extension và các resources kèm theo, sử dụng ADT để gói ứng dụng sử dụng các native extensions. Bạn không thể gói ứng dụng bằng Flash Professional CS5.5 hoặc Flash Builder 4.5.1.
 Lưu ý về ADT:

- AIR Developer Tool (ADT) là một công cụ dòng lệnh đa mục đích để phát triển các ứng dụng AIR. Bạn có thể sử dụng ADT để thực hiện các tác vụ sau:

	+ Gói ứng dụng AIR dưới dạng tệp .air cài đặt .air
	+ Gói ứng dụng AIR như một trình cài đặt gốc - ví dụ như tệp cài đặt .exe trên Windows, .ipa trên iOS hoặc .apk trên Android
	+ Gói gói tiện ích gốc làm tệp AIRE Native Extension (ANE)
	+ Đăng ký một ứng dụng AIR với chứng chỉ số
	+ Thay đổi (di chuyển) chữ ký số được sử dụng cho cập nhật ứng dụng
	+ Xác định thiết bị được kết nối với máy tính
	+ Tạo chứng chỉ đăng ký mã kỹ thuật số tự ký
	+ Cài đặt, khởi chạy và gỡ cài đặt từ xa một ứng dụng trên thiết bị di động
	+ Cài đặt và gỡ cài đặt thời gian chạy AIR trên thiết bị di động từ xa
- ADT là một chương trình Java có trong AIR SDK. Bạn phải có Java 1.5 hoặc cao hơn để sử dụng nó. SDK bao gồm tệp kịch bản để gọi ADT. Để sử dụng kịch bản này, vị trí của chương trình Java phải được bao gồm trong biến môi trường đường dẫn. Nếu thư mục bin AIR SDK cũng được liệt kê trong biến môi trường đường dẫn của bạn, bạn có thể gõ adt trên dòng lệnh, với các đối số thích hợp, để gọi ra ADT. (Nếu bạn không biết cách thiết lập biến môi trường đường dẫn của mình, hãy tham khảo tài liệu của hệ điều hành của bạn.

- Cần ít nhất 2GB bộ nhớ máy tính để sử dụng ADT. Nếu bạn có ít bộ nhớ hơn này, ADT có thể hết bộ nhớ, đặc biệt là khi đóng gói ứng dụng cho iOS.

- Giả sử cả Java và AIR  SDK  đều được bao gồm trong biến đường dẫn, bạn có thể chạy ADT bằng cách sử dụng cú pháp cơ bản sau: adt –command options. Các môi trường phát triển tích hợp nhất, bao gồm Adobe Flash Builder và Adobe Flash Professional có thể đóng gói và đăng nhập các ứng dụng AIR cho bạn. Bạn thường không cần phải sử dụng ADT cho những tác vụ phổ biến này khi bạn đã sử dụng một môi trường phát triển như vậy. Tuy nhiên, bạn vẫn có thể cần phải sử dụng ADT như một công cụ dòng lệnh cho các chức năng không được hỗ trợ bởi môi trường phát triển tích hợp của bạn. Ngoài ra, bạn có thể sử dụng ADT như là một công cụ dòng lệnh như một phần của quá trình tự động xây dựng.
+ Sử dụng gói gói cài đặt gốc.
+ Chỉ định thư mục mở rộng.
+ Đảm bảo rằng tệp ANE hỗ trợ thiết bị mục tiêu của ứng dụng.

Bước 5. Ghi chú lại các public interfaces của lớp ActionScript extension

****Hết****

