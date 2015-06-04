
## 使用
[安装QConf管理端](https://github.com/Qihoo360/QConf/wiki/QConf-%E7%AE%A1%E7%90%86%E7%95%8C%E9%9D%A2%E4%BD%BF%E7%94%A8)后，在lib目录下可以找到库文件libqconf_zk.a 及 libqconf_zk.so


## 接口说明


### zk_init

`int zk_init(const std::string &host);`

Description
> Initial ZooKeeper environment

Parameters
>*host* - address of ZooKeeper cluster.


Return Value
> QCONF_OK if success, other if failed

Example
```c++
QConfZK qconfZk;
if(QCONF_OK == qconfZk.zk_init(host))
{
...
}
```

### zk_close

`void zk_close();`

Description
> Destroy ZooKeeper environment

Parameters

Return Value

Example
``` c++
qconfZk.zk_close();
```

### zk_node_set

`int zk_node_set(const std::string &node, const std::string &value);`

Description
> Set node value, add if not exist

Parameters
>node - path of ZNode need to be add or modify
>
>value - new value of the node

Return Value
> QCONF_OK if success, other if failed
 
 Example
``` c++
if (QCONF_OK != qconfZk.zk_node_set(path, new_value))
{
	// Failed
}
```

### zk_node_delete

`int zk_node_delete(const std::string &node);`

Description
> Delete node

Parameters
>node - ZNode need to be delete.

Return Value
> QCONF_OK if success, other if failed

 Example
``` c++
switch (qconfZk.zk_node_delete(path))
{
        case QCONF_OK:
            // Success
            break;
        case QCONF_ERR_ZOO_NOTEMPTY:
            // children exist
            break;
        default:
            // failed
}
```

### zk_node_get

`int zk_node_get(const std::string &node, std::string &buf);`

Description
>get node value

Parameters
>node - ZNode path.
>
>buf - output parameter, value of the node

Return Value
> QCONF_OK if success, other if failed
  
Example
``` c++
switch(ret = qconfZk.zk_node_get(path, buf))
{
        case QCONF_OK:
            // Success
            break;
        case QCONF_ERR_ZOO_NOT_EXIST:
            // Node not exist
            break;
        default:
            //Failed
}
```

### zk_list

`int zk_list(const std::string &node, std::set<std::string> &children);`

Description
> List all children nodes

Parameters
>node - ZNode path.
>
>children - output parameter,  all children of current node

Return Value
> QCONF_OK if success, other if failed

Example
``` c++
	set<string> list;
    set<string>::iterator it;
    int ret = 0;
    switch (ret = qconfZk.zk_list(path, list))
    {
        case QCONF_OK:
            for (it = list.begin(); it != list.end(); ++it)
            {
                //Success
            }
            break;
        case QCONF_ERR_ZOO_NOT_EXIST:
            // Node not exist
            break;
        default:
            // Failed
    }
```

### zk_list_with_values

` int zk_list_with_values(const std::string &node, std::map<std::string, std::string> &children);`

Description
> List all children nodes with their value

Parameters
>node - ZNode path.
>
>children - output parameter, children node together with their value

Return Value
> QCONF_OK if success, other if failed

### zk_path

` int zk_path(const std::string &path, std::string &new_path);`

Description
> get the formated zookeeper path which is begin with one slash

Parameters
>node - ZNode path.
>
>new path - output parameter the formated zookeeper path

Return Value
> QCONF_OK if success, other if the path is not a legal

Example
```  c++
	string tmp_path;
    if (QCONF_OK != qconfZk.zk_path(path, tmp_path))
    {
        // Failed
    }
```