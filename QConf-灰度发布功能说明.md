##说明
灰度发布功能允许用户
- 设定一些机器使用新配置，另一些使用机器使用就配置
- 观察后全量使用新配置
- 观察后回滚全部使用就配置

##组件支持
要使用灰度功能，需要Qconf agent及管理端接口的配合：
- 目前的最新版agent已经支持灰度发布功能 
- [CentOS 5.x 6.x rpm 包地址](https://github.com/Qihoo360/QConf/releases/tag/1.1.0)
- [c 版manager端接口使用](https://github.com/Qihoo360/QConf/wiki/QConf-%E7%AE%A1%E7%90%86%E7%AB%AF%E6%8E%A5%E5%8F%A3%EF%BC%88C---%EF%BC%89#zk_gray_begin)
- [php 版manager端接口使用](https://github.com/Qihoo360/QConf/wiki/%E7%AE%A1%E7%90%86%E7%AB%AF%E6%8E%A5%E5%8F%A3%E4%BD%BF%E7%94%A8%EF%BC%88PHP%EF%BC%89#%E7%81%B0%E5%BA%A6%E5%8A%9F%E8%83%BD%E7%9B%B8%E5%85%B3)

##使用方式
以php版本接口为例
- 使用管理端grayBegin接口，提供要执行灰度功能的节点键值列表及要使用新配置的机器列表，返回值获得指定当前灰度过程的唯一id
- 以第一步中获得的唯一id为参数调用grayRollback或grayCommit，可进行灰度过程的回滚或全量提交
- 注意：
	- 一次灰度发布过程在全量提交或回滚后结束
	- 同时进行中的多个灰度发布过程之间不能有机器的交集（会导致机器与节点多对多的关系，第一版在管理端禁止）
	- 同时进行中的多个灰度发布过程之间不能有节点的交集

