Welcome to the libjsn wiki!
==============================

###数据结构
所有的JSON结构都使用同一个数据结构 - JSONNode。但其类型子段type不同，支持以下几种类型。

| 类型        | 说明           | 例子  |
| ------------- |:-------------:| -----:|
| **JSON_TYPE_OBJECT** | 对象 | {"name":"string value"} |
| **JSON_TYPE_ARRAY**  | 数组 | [1,2,3,4] |
| **JSON_TYPE_STRING** | 字符串 | "string" |
| **JSON_TYPE_INT** | 整数 | 123 |
| **JSON_TYPE_FLOAT** | 浮点数 | 1.23 |
| **JSON_TYPE_TRUE** |  真值 |
| **JSON_TYPE_FALSE** | 假值 |
| **JSON_TYPE_NULL** | 空值 |

>**JSON_TYPE_OBJECT**和**JSON_TYPE_ARRAY**包含子节点。

###类型判断
**JSONNodeType json_node_get_type(JSONNode *)** 可以获取JSONNode的类型。也可以使用下面这些宏定义来判断。

    * json_node_is_object
    * json_node_is_array
    * json_node_is_int
    * json_node_is_string
    * json_node_is_float
    * json_node_is_true
    * json_node_is_false
    * json_node_is_null
    * json_node_is_number

###节点名
object里面的子节点具有名字。使用

    const char *json_node_get_name(JSONNode *)

获取该名字。对于没有名字的节点，比如数组里的节点，或者根object本身，该函数返回NULL。

###提取子节点
对象(JSON_TYPE_OBJECT)和数组(JSON_TYPE_ARRAY)节点拥有子节点，使用 

    JList *json_node_get_children(JSONNode *)

获取子节点的列表。对于其他类型的节点，该函数永远返回NULL。

object也可以使用

    JSONNode *json_object_get(JSONNode *, const char *)

函数根据子节点名字获取子节点。未找到返回NULL。

###提取节点值。
对于整数(JSON_TYPE_INT)、浮点数(JSON_TYPE_FLOAT)和字符串(JSON_TYPE_STRING)类型的节点。使用下面三个函数分别获取他们的具体值。

    * int64_t json_int_get(JSONNOde *)
    * double json_float_get(JSONNode *)
    * const char *json_string_get(JSONNode *)

###解析字符串
    JSONNode *json_loads_from_data(const char *)

该函数解析JSON格式的字符串。如果失败返回NULL；成功返回一个JSON_TYPE_OBJECT类型的JSONNode作为根节点。

###解析文件
    JSONNode *json_loads_from_file(const char *)

该函数读取一个文件，并作为JSON格式进行解析。如果失败返回NULL；成功返回一个JSON_TYPE_OBJECT类型的JSONNode作为根节点。

###释放资源
    void json_node_free(JSONNode *)

该函数会递归释放所有子节点，因此一个完整的JSON结构只需要对根节点调用一次。

###创建JSON节点

    * JSONNode *json_create_object(void);
    * JSONNode *json_create_array(void);
    * JSONNode *json_create_int(int64_t integer);
    * JSONNode *json_create_float(double floating);
    * JSONNode *json_create_string(const char *data);
    * JSONNode *json_create_string_take(char *data);
    * JSONNode *json_create_string_with_len(const char *data, unsigned int len);
    * JSONNode *json_create_true(void);
    * JSONNode *json_create_false(void);
    * JSONNode *json_create_null(void);

分别创建不同类别的JSON节点。

###添加子节点
对于对象(**JSON_TYPE_OBJECT**)和数组(**JSON_TYPE_ARRAY**)类型的节点，可以添加子节点。

    * void json_object_put_string(JSONNode * node, const char *name, const char *string);
    * void json_object_put_int(JSONNode * node, const char *name, int64_t integer);
    * void json_object_put_float(JSONNode * node, const char *name, double floating);
    * void json_object_put_true(JSONNode * node, const char *name);
    * void json_object_put_false(JSONNode * node, const char *name);
    * void json_object_put_null(JSONNode * node, const char *name);
    * void json_object_put_array(JSONNode * node, const char *name, JSONNode * array);
    * void json_object_put_object(JSONNode * node, const char *name, JSONNode * object);

    * void json_array_add_string(JSONNode * node, const char *string);
    * void json_array_add_int(JSONNode * node, int64_t integer);
    * void json_array_add_float(JSONNode * node, double floating);
    * void json_array_add_true(JSONNode * node);
    * void json_array_add_false(JSONNode * node);
    * void json_array_add_null(JSONNode * node);
    * void json_array_add_object(JSONNode * node, JSONNode * object);
    * void json_array_add_array(JSONNode * node, JSONNode * array);

###生成格式化的字符串
可以将JSONNode结构输出为字符串形式。

    char *json_node_to_string(JSONNode *)

该函数返回一个新分配的字符串。需要在使用结束后释放(**free**)。

###范例
[解析JSON格式的字符串](https://github.com/wiiiky/libjsn/wiki/%E8%A7%A3%E6%9E%90JSON%E5%AD%97%E7%AC%A6%E4%B8%B2)

[从文件中解析JSON](https://github.com/wiiiky/libjsn/wiki/%E8%A7%A3%E6%9E%90JSON%E6%96%87%E4%BB%B6)

[创建JSON结构](https://github.com/wiiiky/libjsn/wiki/%E5%88%9B%E5%BB%BAJSON%E7%BB%93%E6%9E%84)