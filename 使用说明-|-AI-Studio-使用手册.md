# 一、界面预览

打开官网，看到如下页面。

点击右上角【登录】，会跳转到腾讯云官网的登录页面，使用云官网账号登录。

![](https://iai-frontend-static-1258344699.cos.ap-guangzhou.myqcloud.com/aistudio%20wiki%2Fimage2022-6-23_16-55-30.png)

第一栏，是评测服务选项，这里我们选择【语音识别】，最右侧的下拉框中包含两个语音识别接口：录音文件识别、实时语音识别；

由于算法模型针对这两个业务场景，分别做了针对性优化，这里只需选择自己使用的接口即可。

第二栏，说明了如何创建测试集，以及标注文件时的注意事项。

第三栏，是提交测试任务时，需要选择的字段，这里保持和测试音频元信息一致即可。

# 二、操作指引

下面我们通过一个实例，展示下如果进行一次评测流程。

**a. 准备评测语料**

点击页面模板链接，查看测试集的格式样例：

![](https://iai-frontend-static-1258344699.cos.ap-guangzhou.myqcloud.com/aistudio%20wiki%2Fimage2022-6-24_13-24-39.png)

测试语料包含两部分：

> * 音频文件：业务场景中收集的音频数据，采样率为 8k 或 16k
> * 标注文件：通过人工方式，将音频中包含的人声发言，记录到文本文件中

其中，标注文件中数字，需要标识为中文大写形式，例如文本“小明考了98分”，需要标注为“小明考了九十八分”

其他注意事项，参考页面：

![](https://iai-frontend-static-1258344699.cos.ap-guangzhou.myqcloud.com/aistudio%20wiki%2Fimage2022-6-24_13-47-30.png)

测试集制作，可参见 《使用说明 | ASR 测试集制作》

**b. 提交评测任务**

下面新建评测任务

第一步：选择相应参数

根据音频信息，选择对应的识别语言、音频采样率

不同引擎类型，已针对特定场景进行优化，在匹配场景下拥有更好的识别效果，这里选择最适合的引擎类型即可，如下

引擎类型 | 场景
-- | --
16k_zh | 中文通用场景
16k_zh_video | 中文音视频领域
16k_zh_edu | 中文教育场景
16k_zh_medical | 中文医疗场景
16k_zh_dialect | 多方言场景，现已支持 23 中方言

![](https://iai-frontend-static-1258344699.cos.ap-guangzhou.myqcloud.com/aistudio%20wiki%2Fimage2022-6-24_12-43-4.png)

第二步：上传标注测试集

将准备好的测试集，压缩打包，通过页面上传

![](https://iai-frontend-static-1258344699.cos.ap-guangzhou.myqcloud.com/aistudio%20wiki%2Fimage2022-6-24_12-44-40.png)

点击确认提交，完成评测任务的创建。

**c. 获取评测结果**

任务执行过程中，可通过评测页底部的评测任务管理列表，查看任务状态。

![](https://iai-frontend-static-1258344699.cos.ap-guangzhou.myqcloud.com/aistudio%20wiki%2Fimage2022-6-24_12-46-16.png)

任务状态显示【成功】后，点击右侧【查看结果】，即可查看评测结果：

![](https://iai-frontend-static-1258344699.cos.ap-guangzhou.myqcloud.com/aistudio%20wiki%2Fimage2022-6-24_12-47-35.png)

可以看到评测效果指标字准率（即上述字正确率）、WER、插入/删除/替换错误率。

同时，也可点击下面的下载地址，获取评测报告和识别结果文件，进行进一步分析。