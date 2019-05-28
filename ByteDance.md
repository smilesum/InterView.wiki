## 如何查找僵尸进程
```shell
ps -A -o stat,ppid,pid,cmd|grep '^[Zz]'
```