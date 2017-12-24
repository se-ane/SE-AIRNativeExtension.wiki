# Android

Yêu cầu:
* Adobe Flex SDK 4.15.0

* Adobe AIR SDK 3.4 trở lên

* Flash Builder 4.7

* Điện thoại Android API level lớn hơn hoặc bằng 15

Tiến hành tạo project và thêm ANE vào tương tự như phần [Sử dụng ANE trong project Adobe AIR](./ANE-Demo-app)

Bấm chọn debug và chọn debug trên máy 

![Debug Android](./debugging-android.png)

# iOS

Yêu cầu:

* Adobe Flex SDK 4.6 trở lên.

* Adobe AIR SDK 3.4 trở lên.

* iOS Simulator & iOS SDK.

Do Adobe Flex thường không đi kèm cùng AIR SDK, do đó chúng ta cần phải tải riêng [AIR SDK 3.4 trở lên](http://www.adobe.com/devnet/air/air-sdk-download.html).

Sau khi download và giải nén, mở `Terminal` và thực thi lệnh

```bash
ditto air_sdk_folder flex_sdk_folder
```

Chắc chắn rằng IntelliJ đã ghi nhận Flex SDK.

![Flex & IntelliJ](./flex_settings.png)

Kiểm tra file XML của project, thay `AIR_SDK_VERSION` thành phiên bản AIR SDK đã được đi kèm trong Flex SDK ở bước trên (ví dụ: `3.4`)

```xml
<?xml version="1.0" encoding="utf-8" standalone="no"?>
<application xmlns="http://ns.adobe.com/air/application/AIR_SDK_VERSION">

<!-- Adobe AIR Application Descriptor File Template.
...
-->
```

Cuối cùng, tạo debug profile cho iOS Simulator:

![Debug Profiles](./debug-profile.png)

Ấn `Run` hoặc `Debug`, Flex UnitTest/Project sẽ bắt đầu thực thi.