* 新建名为taskname的session：`screen -S taskname`
* 列出当前所有session：`screen -ls`
* detach(脱离)某个session：`screen -d taskname`
* 结束当前session并回到taskname session：`screen -d -r taskname`
* 回到taskname session：`screen -r taskname`
* detach当前session：ctrl+A+D
* kill session taskname: `screen -X -S taskname quit`