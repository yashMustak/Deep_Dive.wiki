# CPP ~~Introduction~~
C++ is an extension to the C language (not completely derive whole properties of c). C++ is a general-purpose programming language. Beyond C, C++ provides classes, inline functions, operator overloading, function name overloading, constant types, references, free store management operators, function argument checking, type conversions, templates, namespaces, and exception handling.

***

First, let's eradicate the confusion that C++ and C have only syntactical differences. Taking most of the differences one by one.

### 1. sizeof()
* In C sizeof('a') equals sizeof(int), while in C++ it equals sizeof(char).
* Since C++ focuses more on user defined data types i.e. classes and structures, we can find some differences in C and C++
```
`int x[10];`
`void fun(){`
`  struct x {int a;};`
`  printf("%d", sizeof(x));`
`}`
```
This gives output as 40 in C compiler(64 bit).
```
int x[10];
void fun(){
  struct x {int a;};
  cout<<sizeof(x));
}
```
This gives output as 4 in C++ compiler(64 bit).