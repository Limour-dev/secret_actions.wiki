repo: https://github.com/Limour-dev/daily_fudan_core
## 第一步
Fork https://github.com/Limour-dev/secret_actions
## 第二步
1. 删除原有的 conf.json
2. 将 conf_template.json 重命名为 conf.json
## 第三步
配置 upstream 为 待远程运行的repo地址 https://github.com/Limour-dev/daily_fudan_core.git
## 第四步
按 daily_fudan_core 的readme准备好参数 "学号+(空格)+密码+(空格)+token+(空格)+uname+(空格)+pwd"
编写以下代码
```python
fudan_argv = "学号 密码 token uname pwd"
ret = run_pythonfile_arg('dailyFudan.py', fudan_argv)
if ret:
    sys_exit(ret)
```
## 第五步
使用[在线加密解密](https://tool.oschina.net/encrypt?type=3)将上面的代码编码为base64：
"ZnVkYW5fYXJndiA9ICLlrablj7cg5a+G56CBIHRva2VuIHVuYW1lIHB3ZCIKcmV0ID0gcnVuX3B5dGhvbmZpbGVfYXJnKCdkYWlseUZ1ZGFuLnB5JywgZnVkYW5fYXJndikKaWYgcmV0OgogICAgc3lzX2V4aXQocmV0KQ=="

将其填入 conf.json 的 exec 配置项，结果如下
```json
{
	"upstream": "https://github.com/Limour-dev/daily_fudan_core.git",
	"exec": "ZnVkYW5fYXJndiA9ICLlrablj7cg5a+G56CBIHRva2VuIHVuYW1lIHB3ZCIKcmV0ID0gcnVuX3B5dGhvbmZpbGVfYXJnKCdkYWlseUZ1ZGFuLnB5JywgZnVkYW5fYXJndikKaWYgcmV0OgogICAgc3lzX2V4aXQocmV0KQ==",
	"usePip": true,
	"usePrint": true
}
```
## 第六步
运行 getconf.py，依次输入 aes_cbc加密的key和IV，选择确认加密y，将配置文件加密，并记好输出的如下信息：
-ck "yourKEY" -civ "yourIV"

## 第七步
将以上改动push到仓库，创建 KEY_IV 的 secrets，内容为第六步得到的 -ck "yourKEY" -civ "yourIV"
![image.png](https://i.loli.net/2021/11/23/Fx1iXNnud34hmk6.png)
## 第八步
手动运行一次action
![image.png](https://i.loli.net/2021/11/23/HlMvzeOy5qgrnDs.png)