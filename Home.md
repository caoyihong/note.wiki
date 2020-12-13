# ssh免密登录
1. 生成秘钥对
`ssh-keygen -t rsa`
默认公钥文件在:`~/.ssh/id_rsa.pub`
2. 将公钥添加到远程主机
`ssh-copy-id user@host`

# git免密验证
1. 配置全局账号
`git config --global user.name "caoyihong"`
`git config --global user.email "caoyihong@xxx"`
2. 生成秘钥对
`ssh-keygen -t rsa -C "caoyihong@xxx"`
3. 将id_rsa.pub文件内容复制到gitlab个人配置界面