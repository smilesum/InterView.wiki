```题目
一个环有10个节点，编号0-9。从0点出发，走N步又能回到0点，共有多少种走法？ 一个乱序数组，求第K大的数。排序方式使用字典序。 一棵二叉树，求最大通路长度。（即最大左右子树高度之和） 面试 使用协程真的能节省时间

设计http协议，A端发送 AAAA，至少让B端知道AAAA已发送完成。 流量总入口为api_gateway，api_gateway挂了会导致全部挂挂，用什么机制增大可用性？ mysql为什么要用b+树，不用平衡二叉树做索引结构？ 创建数据库索引应该怎么考虑？ 使用int 做primary key和使用string 有什么优劣？ 数据库分表的方法？ 表结构，订单纪录： ID， uid, product_id 1 1 1 2 1 2 3 2 1 写一个语句，求卖的最好的 top 10 product_id。

不使用高级工具，只使用Linux自带的工具，你会如何debug? 如何预估一个mysql语句的性能？ go函数中，返回值未命名，发生了panic，但是在函数内recover了。函数返回什么值？比如（伪代码）： func t() int{ defer recover() panic("hi") return 1 } 如果是在命名函数中呢？

func t() (i int){ defer recover() and i=3 panic("hi") return 1 } 输入1，上面函数的返回值是?

 第二波 手写程序 一个数字字符串被5个竖线分隔为6段，如： 123|41|025|43|2|1 竖线可以自由移动（两个竖线不能紧贴），求满足条件：所有分段的数字小于600（如上，123，41，25，43，2，1即满足条件）的所有结果

后台进程有什么特点，如果要你设计一个进程是后台进程，你会考虑什么    假如一个业务依赖单点redis，此redis故障将导致业务不可用，如何改进 redis sharding有哪些做法 当大量数据要求用redis保存，单机单点难以满足需要，设计（换寻找）一个负载均衡的方案 当redis 采用hash做sharding，现在有8个节点，负载方案是 pos = hash(key) % 8，然后保存在pos节点上。这样做有什么好处坏处？当8个节点要扩充到10个节点，应该怎么办？有什么更方便扩充的方案吗？（一致性hash, presharding） 如何保证redis和数据库数据的一致性。比如用户名既保存在数据库，又保存在redis做缓存。有如下操作 update_db(username); update_redis(username)。但是执行update_db后故障，update_redis没有执行。有什么简单办法解决这个问题。
```

## 如何查找僵尸进程
```shell
ps -A -o stat,ppid,pid,cmd|grep '^[Zz]'
```

