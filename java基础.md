# java基本程序设计

## 数据类型

java中，一共有8种基本类型，其中有4种整型、2种浮点类型、1种用于表示Unicode编码的字符单元的字符类型char和一种用于表示真值的boolean类型。

### 整型

长整型数值有一个后缀L或l（如1000000L）。十六进制数值有一个前缀0x或0X（如0xCAFE）。八进制有一个前缀0（如010）。从java7开始，加上前缀0b或0B就可以写二进制数（如0b1001）。

float类型的数值有一个后缀F或f，没有后缀F的浮点数默认为double类型。

### char类型

char类型原本用于表示单个字符。如今，有些Unicode字符可以用一个char值描述，另外一些Unicode字符则需要两个char值。

char类型的字面量值要用单引号括起来。例如：`'A'`是编码值为65所对应的字符常量。它与`"A"`不同，`"A"`是包含一个字符A的字符串。char类型的值可以表为十六进制值，其范围从`\u0000`到`\uffff`

在java中，char类型描述了UTF-16编码中的一个代码单元。

**建议不要在程序中处理char类型，使用字符串作为替代方案。**

### 字符串

java字符串由char值序列组成。char数据类型是一个采用UTF-16编码表示Unicode码点的代码单元。大多数的常用Unicode字符使用一个代码单元就可以表示，而辅助字符需要一对代码单元表示。

`length`方法返回采用UTF-16编码表示的给定字符串所需要的代码单元数量。`codePointCount`方法返回实际的长度，即码点数量。（绝大部分情况下等于length长度）

### 循环

for语句的3个部分应该对同一个计数器变量进行初始化、检测和更新。

# 对象与类

## 面向对象概述

封装（有时称为数据隐藏）是与对象有关的一个重要概念。封装将数据和行为组合在一起，并对对象的使用者隐藏了数据的实现方式。对象中的数据称为实例域（instance field），操纵数据的过程称为方法（method）。对于每个特定的类实例（对象）都有一组特定的实例域值。这些值的集合就是这个对象的当前状态（state）。无论何时，只要向对象发送一个消息，它的状态就有可能发生改变。

实现封装的关键在于绝对不能让类中的方法直接的访问其他类中的实例域。程序仅通过对象的方法与对象数据进行交互。封装给对象赋予了“黑盒”特征，这是提高重用性和可靠性的关键。

在扩展一个已有的类时这个扩展后的新类具有所扩展的类的全部属性和方法。

识别类的简单规则是在分析问题的过程中寻找名词，而方法对应着动词。

局部变量不会自动地初始化为null。

## 静态域与静态方法

**静态工厂方法**相比构造器的优点：

1. 无法命名构造器。构造器的名字必须与类名相同。但有时我们希望返回对象能够见名之义，如：

   ```java
   NumberFormat currencyFormatter = NumberFormat.getCurrencyInstance();
   NumberFormat percentFormatter = NumberFormat.getPercentInstance();
   ```

2. 当使用构造器时，无法改变所构造的对象类型。而有时我们希望返回具体子类对象。

## 方法参数

Java程序总是采用按值调用。方法得到的是所有参数值的一个拷贝，特别是，方法不能修改传递给它的任何参数变量的内容。

对象传参：对象引用的拷贝，而对象引用所指向的对象内容可以修改。（同样是值传参）

证明java对象传参是值调用而不是引用调用的例子（反例）：

```java
public static void swap(Employee x, Employee y) {
	Employee temp = x;
  x = y;
  y = temp;
}
Employee a = new Employee("Tom");
Employee b = new Employee("Bob");
swap(a,b);  // a, b变量指向的对象没有变化
```

## 对象构造

对象构造过程：

1. 类加载时，依照在类中定义的顺序，进行静态域的初始化。
2. 所有数据域被初始化为默认零值。
3. 按照在类中声明的顺序，依次执行所有域初始化语句和初始化块。
4. 执行构造器。

## 包

从基目录编译和运行类（包中的文件放到与完整的包名匹配的子目录中）：

```shell
javac com/example/demo/Hello.java
java com.example.demo.Hello
```

编译器对文件（带有文件分隔符和扩展名`.java`的文件）进行操作。而java解释器加载类（带有`.`分隔符）。

# 接口、lambda表达式与内部类

## lambda表达式

lambda表达式是一个可传递的**代码块**，以及必须传入代码的变量规范，可以在以后执行一次或多次。

lambda表达式形式：参数，箭头（->）以及一个表达式。如果代码要完成的计算无法放在一个表达式中，就可以像写方法一样，把这些代码放在{}中，并包含显式的return语句。

即使lambda表达式没有参数，仍然要提供空括号，就像无参数方法一样；如果可以推导出一个lambda表达式的参数类型，则可以忽略其类型；如果方法只有一个参数，而这个参数的类型可以推导出来，那么可以省略小括号。

无需指定lambda表达式的返回类型。lambda表达式的返回类型总是会由上下文推断出来。因此，对于代码块，如果一个lambda表达式只在某些分支返回一个值，而其他分支不返回，这是不合法的。

```java
// 非法lambda表达式
(int x) -> {if(x>0) return 1;}
```

在一个lambda表达式中使用`this`关键字时，是指创建这个lambda表达式的方法的`this`参数(即调用包含lambda的方法的对象)。

## 函数式接口

对于只有一个抽象方法的接口，需要这种接口的对象时，就可以提供一个lambda表达式。这种接口称为函数式接口。lambda表达式可以转换为接口，即函数式接口。

## 方法引用

有时，可能已经有现成的方法可以完成我们想要传递到其他代码的某个动作，即方法引用。主要有三种情况：

- object::instanceMethod
- Class:staticMethod
- Class::instanceMethod

前两种情况中，方法引用等价于提供方法参数的lambda表达式。如`System.out::println`等价于`x -> System.out.println(x)`或`Math::pow`等价于`(x,y) -> Math.pow(x,y)`

对于第三种情况，第一个参数会成为方法的目标。如`String::compareToIgnoreCase`等价于`(x,y) -> x.compareToIgnoreCase(y)`

类似于lambda表达式，方法引用不能独立存在，总是会转换为函数式接口的实例。

# 异常、断言和日志

## 处理错误

### 异常分类

在java中，异常对象都是派生于`Throwable`类的一个实例。`Throwable`下一层分解为两个分支：`Error`和`Exception`。

`Error`类层次结构描述了java运行时系统的内部错误和资源耗尽错误。应用程序不应该抛出这种类型的对象。

`Exception`层次结构又分为两个分支：一个分支派生于`RuntimeException`；另一个分支包含其他异常。划分两个分支的规则是：由**程序错误**导致的异常属于`RuntimeException`；而程序本身没有问题，但由于像I/O错误这类第三方问题导致的异常属于其他异常。

派生于`RuntimeException`的异常包括：

- 错误的类型转换
- 数组访问越界
- 访问空指针

不是派生于`RuntimeException`的异常包括：

- 试图在文件尾部后面读取数据
- 试图打开一个不存在的文件
- 试图根据给定的字符串查找Class对象，而这个字符串表示的类不存在

> 如果出现`RuntimeException`异常，那么就一定是你的问题

java语言规范将派生于`Error`类或`RuntimeException`类的所有异常称为非受查（unchecked）异常，所有其他的异常称为受查（`checked`）异常。编译器将核查是否为所有的受查异常提供了异常处理器。

一个方法必须声明所有可能抛出的受查异常，而非受查异常要么不可控（Error），要么就应该避免发生（RuntimeException）。

**警告**：当`finally`字句中包含`return`语句时，将会出现意想不到的结果。如果`finally`子句中也有一个return语句，这个返回值将会覆盖原始的返回值。

### 堆栈轨迹

堆栈轨迹（stack trace）是一个方法调用过程的列表，它包含了程序执行过程中的方法调用的特定位置。

# 部署java应用程序

## jar文件

### `MANIFEST.MF`

除了class文件外，每个jar文件还包含一个用于描述归档特征的清单文件（manifest）。清单文件被命名为`MANIFEST.MF`，它位于jar文件的一个特殊`META-INF`子目录中。

可以使用jar命令中的e选项指定程序的入口点，或在`MANIFEST.MF`中指定应用程序的主类：

```
Main-class: com.demo.MainAppClass
```

# 并发

## 中断线程

当线程的run方法执行方法体中最后一条语句后，并经由执行return语句返回时，或者出现了在方法中没有捕获的异常时，线程将终止。

**没有可以强制线程终止的方法。**然而，`interrupt`方法可以用来请求终止线程。

当对一个线程调用interrupt方法时，线程的中断状态将被置位。这是每个线程都具有的boolean标志。每个线程都应该不时地检查这个标志，以判断线程是否被中断。

要想弄清中断状态是否被置位，首先调用静态的`Thread.currentThread`方法获得当前线程，然后调用`isInterrupted`方法：

```java
while(!Thread.currentThread().isInterrupted()) {
	// do more work
}
```

但是，如果线程被阻塞，就无法检测中断状态。这是产生`InterruptedException`异常的地方。当在一个被阻塞的线程（调用sleep或wait）上调用interrupt方法时，阻塞调用将会被`InterruptedException`中断。

没有语言方面的需求要求一个被中断的线程应该终止。中断一个线程不过是引起它的注意。被中断的线程可以决定如何响应中断。

## 线程状态

线程有以下六种状态：

- New 新创建
- Runnable 可运行
- Blocked 被阻塞
- Waiting 等待
- Timed waiting 计时等待
- Terminated 被终止