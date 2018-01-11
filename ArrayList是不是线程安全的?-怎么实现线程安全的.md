# `ArrayList`是不是线程安全的? 怎么实现线程安全的

## 一、

1、使用synchronized关键字；

2.使用Collections.synchronizedList();使用方法如下：

假如你创建的代码如下：List<Map<String,Object>> data=new ArrayList<Map<String,Object>>();

那么为了解决这个线程安全问题你可以这么使用Collections.synchronizedList()，如：

List<Map<String,Object>> data=Collections.synchronizedList(new ArrayList<Map<String,Object>>());

其他的都没变，使用的方法也几乎与ArrayList一样，大家可以参考下api文档；

额外说下 ArrayList与LinkedList；这两个都是接口List下的一个实现，用法都一样，但用的场所的有点不同，ArrayList适合于进行大量的随机访问的情况下使用，LinkedList适合在表中进行插入、删除时使用，二者都是非线程安全，解决方法同上（为了避免线程安全，以上采取的方法，特别是第二种，其实是非常损耗性能的）。

## 二、

```
定义一个类　MyLinkedList extends LinkedList 
实现同步LinkedList.addFirst(); 和 removeLast();方法！ 
MyLinkedList list = new MyLinkedList (); 
List listProxy = Collections.synchronizedList(list); 
用普通方法时用　listprocxy 的方法，　..................... 
或者MyLinkedList 全部实现同步。
```