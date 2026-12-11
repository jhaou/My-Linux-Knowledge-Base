### 一、函数指针
#### 1.函数指针的概念
函数指针是指向函数的指针变量，通过它可以间接调用函数。

```c
int a = 10;
int *p = &a;//普通指针

int add(int a,int b)
{
	return a+b;
}
int(*func)(int,int) = &add;//函数指针
```

#### 2.函数指针的定义
`int (*func)(int, int);`
`返回值类型 (*指针变量名)(参数类型列表);`

#### 3.函数指针的赋值与调用
```c
int add(int a,int b)
{
	return a+b;
}
int (*func)(int,int);
func = &add;//等价func = add
int ret = *func(1,2);
```

#### 4.使用 typedef 简化定义
函数指针的语法比较复杂，可以使用 typedef 定义函数指针类型。
```c
typedef int (*FuncType)(int,int);
FuncType func = &add;
func(1,2); 
```

#### 5.函数指针的实际应用
函数指针主要用于回调函数（Callback）、动态选择函数、统一接口与模块解耦。
例如 Linux 驱动开发中，经常将函数指针作为结构体成员：
```C
struct device_ops {
    int (*open)(void);
    int (*close)(void);
};
int led_open(void)
{
    return 0;
}
int led_close(void)
{
    return 0;
}
int uart_open(void)
{
	return 0;
}
int uart_close(void)
{
	return 0;
}
struct device_ops led_ops = {
    .open = led_open,
    .close = led_close,
};
struct device_ops uart_ops = {
	.open = uart_open,
	.close = uart_close,
};
```