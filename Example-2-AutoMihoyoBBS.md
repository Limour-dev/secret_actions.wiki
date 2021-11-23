repo: https://github.com/Womsxd/AutoMihoyoBBS
## 第一至三步
与 [Example 1 daily_fudan_core](https://github.com/Limour-dev/secret_actions/wiki/Example-1-daily_fudan_core) 相同，只是仓库地址不同
## 第四步
按 [ AutoMihoyoBBS](https://github.com/Womsxd/AutoMihoyoBBS) 的要求成功运行一次 得到 config/config.json 文件
```json
{
    "enable_Config": true, 
    "config_Version": 4, 
    "mihoyobbs_Login_ticket": "***", 
    "mihoyobbs_Stuid": "***", 
    "mihoyobbs_Stoken": "***", 
    "mihoyobbs_Cookies": "***", 
    "mihoyobbs": {
        "bbs_Global": true, 
        "bbs_Signin": true, 
        "bbs_Signin_multi": true, 
        "bbs_Signin_multi_list": [
            2, 
            5
        ], 
        "bbs_Read_posts": true, 
        "bbs_Like_posts": true, 
        "bbs_Unlike": true, 
        "bbs_Share": true
    }, 
    "genshin_Auto_sign": true, 
    "honkai3rd_Auto_sign": false
}
```
然后编写以下代码
```python
conf = '''{
    "enable_Config": true, 
    "config_Version": 4, 
    "mihoyobbs_Login_ticket": "***", 
    "mihoyobbs_Stuid": "***", 
    "mihoyobbs_Stoken": "***", 
    "mihoyobbs_Cookies": "***", 
    "mihoyobbs": {
        "bbs_Global": true, 
        "bbs_Signin": true, 
        "bbs_Signin_multi": true, 
        "bbs_Signin_multi_list": [
            2, 
            5
        ], 
        "bbs_Read_posts": true, 
        "bbs_Like_posts": true, 
        "bbs_Unlike": true, 
        "bbs_Share": true
    }, 
    "genshin_Auto_sign": true, 
    "honkai3rd_Auto_sign": false
}'''

with open('config/config.json', 'w', encoding="utf-8") as f:
    f.write(conf)

ret = run_pythonfile('main.py')
if ret:
    sys_exit(ret)
```
## 第五至八步
与 [Example 1 daily_fudan_core](https://github.com/Limour-dev/secret_actions/wiki/Example-1-daily_fudan_core) 相同，只是 exec 代码改为第四步的代码