# 查找并杀死端口号对应的进程
## 查找端口号对应的进程号
netstat -ano|findstr 端口号
## 找到进程号对应的进程名称
tasklist|findstr 进程号
## 根据进程名称杀死进程
taskkill /f /t /im 进程名称