# XN 虚拟主机管理系统

开发者：XN工作室/XN
官网：https://www.xnns.cc
官方QQ群：904289331
开发者QQ：2261108895

此项目为开源项目禁止倒卖。

基于 PHP 8.0+ 与 MySQL，对接 MyOwnFreeHost(MOFH) 接口。

## 安装
1. 上传至站点目录，访问 /install/index.php
2. 填写数据库信息（库不存在会自动创建）
3. 填写站点名称、管理员账号、MOFH 接口信息
4. 完成后删除 install 目录

## 定时任务
0 3 * * * php /站点目录/cron.php
或访问 https://域名/cron.php?token=后台显示的令牌

本项目与 iFastNet / MyOwnFreeHost 无任何隶属关系。
