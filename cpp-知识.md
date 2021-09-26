## c与c++中struct差异

  a. **C++将struct当成类**来处理，所以C++的struct可以包含构造函数，析构函数，友元等，C++的struct和C++类的不同是**struct成员默认的是public，类成员默认private**  
  b. 由于C++中的**struct是抽象数据类型**，所以**可以继承，多态**，只是因为有class，一般不用struct  
  c. **C语言中struct不是类，只是一些变量的集合体**，不可以有函数，也不能使用类的特征例如public等关键字，可以封装数据却不可以隐藏数据  
  d. **C语言中struct是用户自定义数据类型. C++中struct是抽象数据类型** 

## 指针与引用的区别

  a. 指针是**指向对象的地址**，引用是**引用对象的别名**  
  b. **指针可初始化为空**，指向的对象可以改变，**引用不能为空，必须和引用对象绑定，之后不能改变**  
  c. 不能建立数组的引用 

## new，delete，malloc，free

  - ```
    void *malloc(unsigned int size)
    void free (void* ptr)
    ```
  - 类型：malloc/free是标准库函数，new/delete是C++运算符
  - 失败：malloc失败返回null，new失败抛异常
  - 返回值：malloc返回void指针, new返回有类型的指针
  - 构造析构函数：new/delete会调用构造、析构函数，malloc/free不会
  - 分配位置：malloc在堆上，new在自由存储区上
  - 分配大小：malloc需显示指定，new由编译器根据类型计算
  - 处理数组：malloc需要提前算好，new有专门的new []
  - 扩容：malloc使用realloc，new无法直观处理
  - 重载：malloc不允许重载，new允许重载

## c++性质

- **封装，继承和多态**

## 子类析构时要调用父类的析构函数吗
  - 析构函数调用的次序是**先派生类的析构后基类的析构** 
  - 定义一个对象时**先调用基类的构造函数**、然后调用派生类的构造函数

## 多态，虚函数，纯虚函数
  - 多态：**不同对象接收相同消息时产生不同动作**
  -  C++的多态性具体体现在**运行和编译**两个方面
    - **运行时的多态体现在继承和虚函数** 
    - **编译时的多态体现在函数和运算符的重载**
  - 虚函数
    - 在基类中冠以关键字 virtual 的成员函数，它提供了一种接口界面
    - 允许在派生类中对基类的虚函数重新定义

## 重载 & 重写
  - **重载**
    - 允许存在多个同名函数，而这些函数的**参数表不同**
    - 编译期间已经确定，是静态的
  - **重写**
    - **子类重新定义父类虚函数的方法**
    - 函数调用在编译期间是无法确定的

## main 函数执行以前，还会执行什么代码
  - 全局对象的构造函数会在main函数之前执行

## const char* node = "ABC"
  - 修改node的指向可以: node = new char('p')
  - 修改node指向的字符串不行：*node[2] = "d"

## 运算符优先级
1. 数组下标，圆括号，对象成员，指针成员
2. 自增，自减，强制类型转换，取反，取值，取地址，取非
3. 乘除，取余
4. 加减
5. 移位
6. 大小关系
7. 与
8. 或

## 数组与指针的区别
  - 赋值
    - 指针：同类型指针可以互相赋值；可以对指针变量赋值；
    - 数组：数组只能逐元素拷贝；数组名是指针常量，本身不能被赋值；
  - 存储方式
    - 指针：编译时不会为指针分配存储空间；灵活，指向任意类型；
    - 数组：连续存放；多维数组按一维数组存储，逻辑多维；
  - sizeof
    - 数组：数组长度 = sizeof(数组名) / sizeof(类型)
    - 指针：4（32位）

## 数组传参时会退化为指针
  - C语言以值拷贝的方式传参，如果拷贝整个数组效率太低，并且参数位于栈上，导致栈溢出
  - 因此C语言将数组的传参退化为指针，传数组首元素的地址
  - 指针变量+1, 不是加一个地址量(即一个字节), 而是加一个内存单元, 具体的长度由指针类型决定 
  - 数组名在两种情况下不被视为指向起始元素的指针
      a. 作为sizeof运算符的操作数
      b. 作为取址运算符&的操作数

## 智能指针

- 为了更加**容易且安全**的使用动态内存，引入了智能指针。智能指针的行为类似常规指针，重要的区别是它负责**自动释放所指向的对象**。创建智能指针时必须提供额外的信息，指针可以指向的类型。
- 智能指针管理**在堆上分配的内存**，它将普通的指针**封装为一个栈对象**。当栈对象的生存周期结束后，会在析构函数中释放掉申请的内存，从而**防止内存泄漏**。
- 标准库提供的两种智能指针的区别在于管理底层指针的方法不同，**shared_ptr允许多个指针指向同一个对象，unique_ptr则“独占”所指向的对象（替换auto_ptr）**。 
- shared_ptr
  - 独有操作
    - make_shared : 返回shared_ptr
    - shared_ptr<T> p(q) : p是q的拷贝，递增q的计数器，q中的指针必须能转为T*
    - p = q : 递减p的引用计数，增加q的引用计数
    - p.unique() : 若p.use_count() == 1，return true
    - p.use_count() : 返回与p共享对象的智能指针数量
  - 当shared_ptr的计数器变为0时，释放所管理的对象。
  - shared_ptr的析构函数会递减它所指向的对象的引用计数。如果引用计数变为0，shared_ptr的析构函数就会销毁对象，并释放它所占用的内存 
- unique_ptr
  - 实现独占式拥有或严格拥有概念，保证同一时间内只有一个智能指针可以指向该对象
- weak_ptr
  - 当两个对象相互使用一个shared_ptr成员变量指向对方，会造成循环引用，使引用计数失效，从而导致内存泄漏
  - weak_ptr 是一种**不控制对象生命周期**的智能指针, 它指向一个 shared_ptr 管理的对象. 进行该对象的内存管理的是那个强引用的shared_ptr， weak_ptr只是提供了对管理对象的一个访问手段。
  - weak_ptr 设计的目的是为配合 shared_ptr 而引入的一种智能指针来协助 shared_ptr 工作, 它只可以从一个 shared_ptr 或另一个 weak_ptr 对象构造, 它的**构造和析构不会引起引用记数的增加或减少**。weak_ptr是用来**解决shared_ptr相互引用时的死锁问题**,如果说两个shared_ptr相互引用,那么这两个指针的引用计数永远不可能下降为0,资源永远不会释放。
  - 它是**对对象的一种弱引用，不会增加对象的引用计数**，和shared_ptr之间可以相互转化，shared_ptr可以直接赋值给它，它可以通过调用lock函数来获得shared_ptr。 

```c++
class Counter {
public:
    Counter() : s(0), w(0) {};
    int s;	//share_ptr的引用计数
    int w;	//weak_ptr的引用计数
};

template <class T>
class WeakPtr;

template <class T>
class SharePtr{
public:
    SharePtr(T *p = 0) : _ptr(p) {
        cnt = new Counter();
        if (p) cnt->s = 1;
    }
    
    ~SharePtr() {
        release();
    }

    SharePtr(SharePtr<T> const &s) {
        _ptr = s._ptr;
        (s.cnt)->s++;
        cnt = s.cnt;
    }
    
    SharePtr(WeakPtr<T> const &w) {
        _ptr = w._ptr;
        (w.cnt)->s++;
        cnt = w.cnt;
    }
    
    SharePtr<T> &operator = (SharePtr<T> &s) {
        if (this != &s) {
            release();
            (s.cnt)->s++;
            cnt = s.cnt;
            _ptr = s._ptr;
        }
        return *this;
    }
    
    T &operator*(){
        return *_ptr;
    }
    
    T *operator->(){
        return _ptr;
    }
    
    friend class WeakPtr<T>;

protected:
    void release(){
        cnt->s--;
        if (cnt->s < 1) {
            delete _ptr;
            if (cnt->w < 1) {
                delete cnt;
                cnt = NULL;
            }
        }
    }

private:
    T *_ptr;
    Counter *cnt;
};
```