1、opencv分windows版本和linux版本

### windows平台
直接可以在官网下载[opencv-3.4.10-vc14_vc15.exe](https://github.com/opencv/opencv/releases/download/3.4.10/opencv-3.4.10-vc14_vc15.exe)安装即可，安装完会出现opencv文件夹在build\java目录下有我们需要的opencv-3410.jar，x64/opencv_java3410.dll，x86/opencv_java3410.dll文件；
也可以直接右键使用7-zip打开文件，在build/java和build/lib 两个目录下

### linux平台
需要手动下在source包[OpenCV3.4.2](https://github.com/opencv/opencv/archive/refs/tags/3.4.2.zip)手动编译,下载包可以放在任何位置，比如~/ 主目录下
```
cd /usr/local/opencv-3.4.10
mkdir build
cd build
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -DBUILD_TESTS=OFF ..
make -j8
sudo make install
```
**务必要注意一个事项，需要安装ant和配置JAVA_HOME，否则bulid/bin目录下不会生成opencv-342.jar，build/lib 也不会生opencv_java342.dll文件**
```
vi ~/.bashrc
export JAVA_HOME=/opt/jdk_1.8.209

sudo apt-get install ant
sudo apt-get install cmake


vi /etc/sudoers

```

### 如何和springboot调用 
windows平台 假设dll文件路径D:\\opencv\\lib\\opencv_java342.dll，可以把D:\\opencv\\lib\\添加到环境变量PATH中，也可以启动时增加VM参数 
运行时需要在VM arguments中添加-Djava.library.path=对应dll存放的路径，不然会出现如下错误
```
-Djava.library.path=D:\\opencv\\lib\\
```
```
@Configuration
public class NativeConfig {
    static {
        System.loadLibrary(Core.NATIVE_LIBRARY_NAME);
    }
}
Caused by: java.lang.UnsatisfiedLinkError: no opencv_java3410 in java.library.path
    at java.lang.ClassLoader.loadLibrary(ClassLoader.java:1860) ~[na:1.8.0_251]
    at java.lang.Runtime.loadLibrary0(Runtime.java:870) ~[na:1.8.0_251]
    at java.lang.System.loadLibrary(System.java:1122) ~[na:1.8.0_251]
    at com.springboot.opencv.NativeConfig.<clinit>(NativeConfig.java:10) ~[classes/:na]
```

### maven 工程如何引入opencv_340.jar
#### pom.xml
```
  <dependency>
            <groupId>com.javaml</groupId>
            <artifactId>javaml</artifactId>
            <version>0.1.7</version>
            <scope>system</scope>
            <systemPath>${basedir}/lib/javaml-0.1.7.jar</systemPath>
        </dependency>

        <dependency>
            <groupId>org.opencv</groupId>
            <artifactId>opencv</artifactId>
            <version>3.4.2</version>
            <scope>system</scope>
            <systemPath>${basedir}/lib/opencv-342.jar</systemPath>
        </dependency>
```
当使用spring-boot-maven-plugin打包时，需要注意如果includeSystemScope 不设置，默认值为false，不会将maven本地引入的jar打到包中
```
           <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <configuration>
                   ** <includeSystemScope>true</includeSystemScope>**
                </configuration>
            </plugin>
```

### 参考
```
 https://segmentfault.com/a/1190000023556069 
https://docs.opencv.org/3.4/d7/d9f/tutorial_linux_install.html
```