## JVM和java新特性

1.java内存区域

jdk1.7: 堆，本地栈帧，虚拟机栈帧，程序计数器，方法区，直接内存

jdk1.8:堆，本地栈帧，虚拟机栈帧，程序计数器，方法区,元空间

2.那些情况会出现outofmemoryError和堆溢出的情况

除了程序计数器外，其他的区域都可能出现outofMemoryError的情况，内存泄露，对象使用完了确没有释放，造成stack一直增长，threadLocal没有调用remove（）内存膨胀，短时间内创建了大量对象这两种情况都会出现堆溢出的情况。

3.字符串常量池

字符串常量池会缓存一些常用的对象值，减少对内存消耗针对字符串的创建也开发，避免重复创建

```java
// 在字符串常量池中创建字符串对象 ”ab“
// 将字符串对象 ”ab“ 的引用赋值给给 aa
String aa = "ab";
// 直接返回字符串常量池中字符串对象 ”ab“，赋值给引用 bb
String bb = "ab";
System.out.println(aa==bb); // true
```

4.如何分析对象是否已经死亡

- 引用计数法：给对象添加一个计数器，每当被引用时计数加一，但是可能出现相互引用不被回收的问题
- 可达性算法：重root节点出发，向下搜寻，可以被找到的则存活，否则被回收

5.垃圾回收算法有那些

- 标记清除算法：首先标记出不需要清除的对象，未被标记的对消则被回收，缺点是容易造成内存碎片化
- 标记整理算法：首先标记出不需要清除的对象，未被标记的对消则被回收后，将碎片内存整理成块
- 复制算法：将内存分为两块相同大小的区域，清除对象后，将存活下来的对象整体复制移动到另一片内存

6.双亲委派机制

当一个类要被加载时，首先当前加载器会找自己的父类加载器，交给父类加载，父类同样如此，如果父类都无法加载则由自己加载。这样的做法是为了避免重复加载。

另外，类加载器之间的父子关系一般不是以继承的关系来实现的，而是通常使用组合关系来复用父加载器的代码。

```java
public abstract class ClassLoader {
  ...
  // 组合
  private final ClassLoader parent;
  protected ClassLoader(ClassLoader parent) {
       this(checkCreateClassLoader(), parent);
  }
  ...
}
```

如何打破委派机制？

重写loadclass()方法打破双亲委派模型，重写 `loadClass()`方法之后，我们就可以改变传统双亲委派模型的执行流程。例如，子类加载器可以在委派给父类加载器之前，先自己尝试加载这个类，或者在父类加载器返回之后，再尝试从其他地方加载这个类。具体的规则由我们自己实现，根据项目需求定制化。



7.java8 什么是lambda表达式

Lambda表达式可以把一段行为作为参数传递，是函数式接口实例的一种简洁表达。

```java
List<String>names = Arrays.asList("Java","Go","Rust");
names.forEach(name->System.out.println(name));
//lambda写法
names.forEach(System.out::println);
```

8.java 9 的List.of()和Arrays.asList()有什么区别？

- List.of()返回不可修改列表，不能执行 add()、remove()、或set()，并且不允许null元素
- Arrays.asList()返回数组的定长视图，不能增删元素，但可以通过set()修改元素。
- Arrays.asList()与原数组相互影响，修改其中一方的元素，另一方也能看见。

同类的Set.of()和Map.of()除了不允许null，还会拒绝重复元素或重复键

