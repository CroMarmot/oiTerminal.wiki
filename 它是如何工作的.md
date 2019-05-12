# 工作逻辑

## contest.py/problem.py
1. 通过模拟网页请求获取比赛页面
2. 通过`oiTerminal/platforms`的具体实现提取 题目描述和样例
3. 生成文件`dist/比赛平台名/比赛id/题目号.{in/out}.测试点号`
4. 生成文件`dist/比赛平台名/比赛id-语言/题目号.语言文件后缀` (相关配置见`lang.json`和`config.json`，如果你需要定义语言模板，应该把模板代码放在`template/`文件夹中，且温建平和`lang.json`中的`template`字段保持一致
5. 生成文件`dist/比赛平台名/比赛id-语言/state.json` 目前包含`oj`,`contestID`,本地语言`lang`,oj的语言标识`up_lang` 例如:`{"oj": "Codeforces", "contestId": "1153", "lang": "C++17", "up_lang": "54"}`
6. 建立`测试`和`提交`脚本的软链接
7. 跳转到生成的代码文件

## lang.py
1. 不带参数，获取`lang.json`中的本地语言支持的配置(相关配置`config.json`中`lang`字段)
2. 带`--oj`参数,例如`--oj cf`,模拟网页请求cf，获取语言支持 键值对。(相关配置`config.json`的`up_lang`字段)

## test.py
1. 读取`contest.py/problem.py`生成的`state.json`（见上）只关心`contestId`和`lang`字段
2. 创建`TEST`文件夹，把代码复制到TEST中，例如`A.cpp`复制到`TEST/Main.cpp`
3. 调用 编译 运行 命令，配置见`lang.json`
4. 获取运行时间，比较结果，如果结果不同调用diff展示差异

## submit.py
1. 模拟网页请求，获得页面，模拟填表，完成登录。(相关配置和文件,`config.json`中的用户名和密码,生成的`state.json`的`oj`)
2. 跳转到对应题目页面，模拟填表,完成提交。(相关配置和文件,`state.json`中配置的`contestId`,命令行传入的题目号)
3. 获取结果,模拟请求结果页，或这访问网站提供的结果查询api(如cf是提供的api)，分析返回数据。


