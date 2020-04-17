因为 IDEA 的小 BUG，参照下面流程解决试试，我当初就是这种情况，被坑死了。。

1、找到对应的 pom.xml 文件
2、将有红色波浪线的 dependency 对应的 <dependency></dependency> 全部删除，保存后
3、再进行撤销操作（Ctrl+z），然后红线就消失啦！
参考原文链接：https://blog.csdn.net/qq784515681/java/article/details/79538316