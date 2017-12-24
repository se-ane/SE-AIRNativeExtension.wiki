## Yêu cầu:
* Flash Builder
* Flex SDK 4.15.0
## Development:
1. Hàm '_createExtensionContext_' nhận vào 2 giá trị: id của native extension package, id này giống với khai báo trong file extension.xml bên dưới và hành vi cụ thể mong muốn từ native extension (không bắt buộc)

```extContext = ExtensionContext.createExtensionContext("my.extension.volume", "");```

`<extension xmlns="http://ns.adobe.com/air/extension/3.1">` 
    `<id>my.extension.volume</id>`

2. Cần tạo thêm 1 thư viện default tương tự thư viện action script, tuy nhiên các phần gọi đến extension context thì bỏ đi. Thư viện này để nhằm mục đích trong các trường hợp app chạy trên các thiết bị mà ANE không hỗ trợ (hiện ANE chỉ hỗ trợ trên android và iOS) thì sẽ không bị crash.

## Build
1. Khi build nếu gặp lỗi sau:
> Invalid swc file. The extension NameSpace requires the SWF version to be X or lower

Giải pháp: Bổ sung compiler arguments bằng cách click chuột phải vào project, chọn Properties -> Flex Library Compiler -> Additional compiler arguments: _-swf-version=X_

2. File build *.swc sẽ nằm trong thư mục debug. Lấy file library.swf bằng cách giải nén file *.swc