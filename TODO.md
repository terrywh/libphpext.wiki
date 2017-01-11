原生类型封装
* [x] value - struct zval 类型包装；
* [x] string - zend_string 类型包装；
* [ ] string to value 类型转换；
* [x] array - zend_array 类型包装；
* [x] array_value - array 数组元素包装（引用设定）；
* [ ] array to value 类型转换；
* [x] parameters - 函数参数；
* [x] callable - 回调函数；
* [ ] callable to value 类型转换；

扩展组装
（尽量按照 wrapper 方式实现 wrapper { implementor } 便于进行传递）
* [ ] extension - zend_module
* [ ] function_entry - 包裹 c++ 原生函数；
* [ ] class_entry - 定义 zend_class_entry 及相关 C++ 引用指针的封装；
* [ ] ini_entry - 定义 zend_ini_entry；
* [ ] method_entry

继承扩展
* [ ] class_base - 提供 zend_object 引用及属性访问；

功能调用
* [ ] ini_get - 读取 ini 设置值；
