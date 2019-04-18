# 工作原理

## parser
1. 通过模拟网页请求获取比赛页面
2. 通过`oiTerminal/platforms`的具体实现提取 题目描述和样例
3. 生成文件`dist/比赛平台名/比赛id/题目号.{in/out}.测试点号`
4. 生成文件`dist/比赛平台名/比赛id-语言/题目号.语言文件后缀` 相关配置见`lang.json`和`config.json`
5. 生成文件`dist/比赛平台名/比赛id-语言/state.json` 目前包含`oj`,`contestID`,本地语言`lang`,oj的语言标识`up_lang` 例如:`{"oj": "Codeforces", "contestId": "1153", "lang": "C++17", "up_lang": "54"}`
6. 建立`测试`和`提交`脚本的软链接
7. 跳转到生成的代码文件