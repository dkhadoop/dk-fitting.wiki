# 全部打包
mvn clean install

# 部分打包
进入相关模块目录执行 mvn clean install

# 安装包获取
每个子模块下面target 目录下的 *-assembly.zip 文件即为安装包 。
如不想使用install web项目进行管理，直接上传安装到相关组件服务器解压配置即可使用（具体使用参考用户开发使用手册）。