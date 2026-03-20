# C++
## 构造函数的分类及调用
### 按照参数分类
* 无参构造（默认构造函数）

```cpp
class Person{
	age = a;
public:
	Person()
	{
		cout << "Person的无参构造函数调用" << endl;
	}
};
```
* 有参构造
```cpp
class Person{
	age = a;
public:
	Person(int a)
	{
		age = a;
		cout << "Person的有参构造函数调用" << endl;
	}
};
```
### 按照类型分类
* 普通构造函数
  上面两种都是普通构造函数
* 拷贝构造函数
```cpp
class Person{
	age = a;
public:
	Person(const Person &p)
	{
		age = p.age;
		cout << "Person的拷贝构造函数调用" << endl;
	}
};
```
---
### 调用
* 括号法
* 显示法
* 隐式转换法
```cpp
void test01()
{

	//括号法
	Person p1;  //无参
	Person p2(10);  //有参
	Person p3(p2);  //拷贝
	
	Person p1();  //这行代码会被认为是一个函数声明，而不是创建对象
	
	//显示法
	Person p1;  //无参
	Person p2 = Person(10);  //有参
	Person p3 = Person(p2);  //拷贝构造
	
	Person(10);   //匿名对象，特点:当前行执行结束后，系统会立即回收匿名对象
	
	//不要利用拷贝构造函数初始化匿名对象
	//Person(p3)  等价于 Person p3
	
	//隐式转换法
	Person p4 = 10; //相当于Person p4 = Person(10);
	Person p4 = p3;  
}
```
---
## 构造函数的调用规则
默认情况下， c++编译器至少给一个类添加3个函数
* 默认构造函数（无参，函数体为空）
* 默认析构函数（无参，函数体为空）
* 默认拷贝构造函数，对属性进行值拷贝
拷贝函数调用规则如下：
* 如果用户定义有参构造函数，c++不在提供默认无参构造函数，但是会提供默认拷贝构造
* 如果用户定义了拷贝构造函数，c++不再提供其他构造函数


## 初始化列表

c++提供的初始化列表语法可以用来初始化属性

### 语法
`构造函数(): 属性1(值1)，属性2(值2) ...{}

### 示例
```cpp
class Person{
	int m_A;
	int m_B;
	int m_C;
public:
	//传统初始化方法
	Person(int a,int b,int c)
	{
		m_A = a;
		m_B = b;
		m_C = c;
	}
	
	//初始化列表
	Person(int a,int b,int c):m_A(a),m_B(b),m_C(c) {}
};
```

链表的示例：
```cpp
struct ListNode {
	int val; // 节点上存储的元素
	ListNode *next; // 指向下⼀个节点的指针
	ListNode(int x) : val(x), next(NULL) {} // 节点的构造函数
};
```