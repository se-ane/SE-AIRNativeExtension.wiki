## Yêu cầu:
* Adobe Flex SDK 4.15.0
* Adobe AIR SDK 3.4 trở lên
* Flash Builder 4.7

## Development:
1. Thêm ANE vào project: 
* Tạo 1 package _ane_ và copy file build *.ane vào để tiện quản lý

* Thêm ANE vào project: Click chuột phải vào project -> Properties -> Flex Build Path -> Native Extension -> Add ANE -> Chọn browse đến file *.ane trong project

![Add ANE](./add-ane.png)
* Chọn Flex Build Packaging -> Google Android -> Native Extension -> bấm tích vào ô Package -> OK. Làm tương tự với Apple iOS trong trường hợp có hỗ trợ Apple iOS

![Add ANE Packaging](./add-ane-packaging.png)

2. Sử dụng ANE
* Khai báo:

    `private var controller:VolumeController = VolumeController.instance;`

* Gắn EventListener:

    `// add listener`

    `controller.addEventListener( VolumeEvent.VOLUME_CHANGED, onVolumeChanged );`

* Gọi các hàm của thư viện: 

    `controller.setVolume(value)`

    `controller.getCurrentVolume()`
