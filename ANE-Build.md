# Building ANE File

Yêu cầu:

* [Android *.jar build](./[Android]-ANE-Build.md)

* [iOS *.a build](./[iOS]-ANE-Build.md)

* [AS3](./[AS3]-ANE-Build.md)

```bash
build directory
    android
        -volumenativelib.jar
        -library.swf (main ActionScript library)
    ios
        -libIOSVolumeLib.a
        -library.swf (main ActionScript library)
    default
        -library.swf (default library)
    -extension.xml
    -SWC for main ActionScript library
```

`extension.xml`

```xml
<extension xmlns="http://ns.adobe.com/air/extension/AIR_SDK_VERSION">
    <id>my.extension.volume</id>
    <versionNumber>0.0.1</versionNumber>
    <platforms>
        <platform name="Android-ARM">
            <applicationDeployment>
                <nativeLibrary>volumenativelib.jar</nativeLibrary>
                <initializer>my.extension.volume.VolumeExtension</initializer>
            </applicationDeployment>
        </platform>
        <platform name="iPhone-ARM">
            <applicationDeployment>
                <nativeLibrary>libIOSVolumeLib.a</nativeLibrary>
                <initializer>VolumeExtensionInitializer</initializer>
            </applicationDeployment>
        </platform>
        <platform name="default">
            <applicationDeployment/>
        </platform>
    </platforms>
</extension>
```

Build command:

```bash
$adt -package -target ane VolumeController.ane extension.xml -swc VolumeController.swc -platform Android-ARM -C android . -platform default -C default . -platform iPhone-ARM -C ios .
```