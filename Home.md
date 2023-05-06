# 为什么有此清单？
* 以最小必要阅读资料为出发点，寻找了解chatgpt技术原理方向上最高质量阅读资料；


# 阅读目标拆解
## 搞清楚以下问题
* chatGPT的迭代史
* chatGPT的核心技术
* chatgpt跟传统的NLP技术相比，进步的地方是什么？
* chatgpt所带来的场景重构有哪些？产品的机会有哪些？
* chatGPT所带来的影响力？如何理解是所谓的iphone时刻？


# 资料筛选逻辑
* 以技术理解为主线；
* 第一手资料最重要；包括核心的论文以及openai老板们的分享；
* 其次是二手解读；
* 宏观论述+科普第三；
* **_资料会随着时间不断更新_**


# GPT资料列表
## 第一手资料
### Paper
* 2017 [Attention Is All You Need](https://arxiv.org/abs/1706.03762) - 这篇论文介绍了原始的 Transformer 的结构，是 Transformer 系列的基础。
* GPT1~GPT4 Openai
  * 2018 [Improving language understanding by generative pre-training](https://openai.com/research/language-unsupervised) - 这篇论文介绍了另一个流行的预训练模型，也就是被后人所熟知的 GPT-1。
  * 2019 [Language models are unsupervised multitask learners](https://www.semanticscholar.org/paper/Language-Models-are-Unsupervised-Multitask-Learners-Radford-Wu/9405cc0d6169988371b2755e573cc28650d14dfe) - 这篇论文引入了 GPT-2。
  * 2020 [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165) - 这篇论文引入了 GPT-3。
  * 2022 [Training lanquage models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) - 这篇论文提出了一种 RLHF 的方式
  * 2023 [GPT-4 technical report](https://arxiv.org/abs/2303.08774)
* 2022 [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903)

### Talks
* openai CEO
  * [Sam Altman: OpenAI CEO on GPT-4, ChatGPT, and the Future of AI | Lex Fridman Podcast](https://www.youtube.com/watch?v=L_Guz73e6fw)
  * [OpenAI CEO Sam Altman | AI for the Next Era](https://www.youtube.com/watch?v=WHoWGNQRXb0&t=2s)
* openai CTO
  * [Ilya Sutskever (OpenAI Chief Scientist) - Building AGI, Alignment, Spies, Microsoft, & Enlightenment](https://www.youtube.com/watch?v=Yf1o0TQzry8)
  * [GPT-4创造者：第二次改变AI浪潮的方向](https://mp.weixin.qq.com/s/rZBEDlxFVsVXoL5YUVU3XQ)
  * [黄仁勋与OpenAI首席科学家Ilya Sutskever的炉边谈话 4K 中文字幕](https://www.bilibili.com/video/BV1Tc411L7UA/?spm_id_from=333.337.search-card.all.click)

## 第二手解读资料
### Course
* [李宏毅【機器學習 2023】(生成式 AI)](https://www.youtube.com/playlist?list=PLJV_el3uVTsOePyfmkfivYZ7Rqr2nMk3W)
* [RLChina 2023 ChatGPT 和大模型春季课程](http://rlchina.org/topic/652)

### paper
* [Sparks of Artificial General Intelligence: Early experiments with GPT-4](https://arxiv.org/abs/2303.12712)

### Talks
* [What is ChatGPT doing...and why does it work?](https://www.youtube.com/watch?v=flXrLGPY3SU)
* [GPT-4论文精读](https://www.youtube.com/watch?v=K0SZ9mdygTw)
* [GPT，GPT-2，GPT-3 论文精读](https://www.youtube.com/watch?v=t70Bl3w7bxY)
* [OpenAI Codex 论文精读【论文精读】](https://www.youtube.com/watch?v=oZriUGkQSNM)
* [Sparks of AGI: early experiments with GPT-4](https://www.youtube.com/watch?v=qbIk7-JPB2c)

### blog
* [理解大语言模型——10篇论文的简明清单](https://mp.weixin.qq.com/s/h7Pam1mepgd18aeqn7_3hw)
* [ChatGPT的各项超能力从哪儿来？万字拆解追溯技术路线图来了！](https://mp.weixin.qq.com/s/7N3HveaIfn2N-zKjBoRL1A)
* [通向AGI之路：大型语言模型（LLM）技术精要](https://zhuanlan.zhihu.com/p/597586623)
* Transformer
  * [Visualizing A Neural Machine Translation Model (Mechanics of Seq2seq Models With Attention)](https://jalammar.github.io/visualizing-neural-machine-translation-mechanics-of-seq2seq-models-with-attention/?ref=indigox.me)
  * [What Are Transformer Models and How Do They Work?](https://txt.cohere.ai/what-are-transformer-models/)
  * [How Transformers Work](https://towardsdatascience.com/transformers-141e32e69591)
  * [小白看得懂的 Transformer (图解)](https://mp.weixin.qq.com/s/VrzkxEVBAO6abJcUsYGr0Q)
  * [了解 Transformers 是如何“思考”的](https://mp.weixin.qq.com/s/oNd_Qt2Sax1XR8QvDSoDhQ)
  * [为什么现在的大语言模型（LLM）都是Decoder-only的架构？](https://mp.weixin.qq.com/s/ZsHX-M9pisUvG9vqfzdzTQ)
* LLM大语言模型
  * [Compression for AGI](https://www.youtube.com/watch?v=dO4TPJkeaaU)
  * [压缩即泛化，泛化即智能](https://mp.weixin.qq.com/s/tSj9npIPg8IlYr2jbtg-Og)
  * [Understanding Large Language Models](https://magazine.sebastianraschka.com/p/understanding-large-language-models?utm_source=substack&utm_medium=email)
* Prompt
  * [五万字综述！Prompt Tuning：深度解读一种新的微调范式](https://mp.weixin.qq.com/s/-lfq63NrsqUgmvYNzogCew)
* RLHF
  * [ChatGPT 背后的“功臣”——RLHF 技术详解 ](https://mp.weixin.qq.com/s/TLQ3TdrB5gLb697AFmjEYQ)
  * [ChatGPT (可能)是怎麼煉成的 - GPT 社會化的過程](https://www.youtube.com/watch?v=e0aKI2GGZNg)


## 第三手资料
* talks
  * [Foundation models and the next era of AI](https://www.youtube.com/watch?v=HQI6O5DlyFc)
  * [万字科普GPT4为何会颠覆现有工作流](https://www.bilibili.com/video/BV1MY4y1R7EN/)
  * [拾象科技 — OpenAI 闭门讨论会](https://mp.weixin.qq.com/s/AxX-Q7njegNTAxMkYFwsfA)
  * [ChatGPT技术分析](https://mp.weixin.qq.com/s/DdmAghMWHFq6kJldnbq37Q)
  * [详解现象级ChatGPT发展历程、原理、技术架构详解和产业未来](https://mp.weixin.qq.com/s/qVNsJRQXzBdctIp5RiSCRA)
* blog
  * [ChatGPT Is a Blurry JPEG of the Web ](https://www.newyorker.com/tech/annals-of-technology/chatgpt-is-a-blurry-jpeg-of-the-web)
  * [万字长文：一文看懂GPT风口，有哪些创业机会？](https://mp.weixin.qq.com/s/gPqOAzX4sWZtXDPFjc16Ow)
  * [这一轮AI会带来什么样的范式转移？](https://mp.weixin.qq.com/s/oXdIJ9hdSp7Ls4CuaNFiXw)
  * [理解 AI 驱动的软件 2.0 智能革命](https://www.indigox.me/the-evolution-of-machine-intelligence/)
  * [Does One Large Model Rule Them All?](https://maithraraghu.com/blog/2023/does-one-model-rule-them-all/)

MIT深度学习入门课程

《GPT-4 ，通用人工智能的火花》论文内容精选与翻译  https://mp.weixin.qq.com/s/VYV-Hj6deQ5J0sps0u3PYg

学堂在线--以GPT等大模型为代表的新型人工智能技术的革命性影响及对教育的启示
https://www.xuetangx.com/live/live20211209IT005/live20230216IT004/16712224/34068717?channel=i.area.home_live_ad

吴恩达和OPENAI官方《提示工程课》
https://www.bilibili.com/video/BV1No4y1t7Zn?p=2&vd_source=6e5439d6efa440bd8a451550d60122dc
https://mp.weixin.qq.com/s/K5Hf2k6PXPLIq1DaQCWKag
https://mp.weixin.qq.com/s/6NGvgcKxeGiD_zyirwu3yQ

陆奇分享
https://mp.weixin.qq.com/s/to5wEbsntRNVGx1grtPHOQ
https://freeai-cms.battletimes.cn/app/contents/29/6534.html?share_id=d375fb54c7fb435a84e46364c5138d371682559932338

斯坦福炉边对话：中美AI大模型的未来之路
雷鸣：https://mp.weixin.qq.com/s/r3ZctWnT1aMaWwD_aqKWlQ
程浩：https://mp.weixin.qq.com/s/vFbViDhSRLrrxmJLlEJaPA

程浩：AI大模型创业的生死5问：https://mp.weixin.qq.com/s/awbpnSJfJFtnPdhdC0OAjw



ChatGPT之父：他是“第二个马斯克”还是末日制造者？ https://mp.weixin.qq.com/s/-NT-gchnHpYeHPzsyRU7Ag
GPT之父谈未来五年的AI：模型规模见顶，下个突破点在用好AI涌现特质  https://mp.weixin.qq.com/s/WushU5NtU4futwjnVyQAiw
GPT之父Ilya最新斯坦福访谈全文：AI意识，开源和OpenAI商业化，AI研究的未来  https://mp.weixin.qq.com/s/SfmCVnZYqz__9qeyzKxyvA

Ilya Sutskever（OpenAI 首席科学家）谈论构建 AGI、alignment、未来模型和启蒙等问题  https://mp.weixin.qq.com/s/lQ8-7tEfQRTUoW9GHhMz_g

Greg Brockman 实时解锁 ChatGPT 新能力：构建面向 AI 的工具，真正实现人机共生 https://mp.weixin.qq.com/s/05jXZYt5aIpVcizOCAH5FQ
https://www.ted.com/talks/greg_brockman_the_inside_story_of_chatgpt_s_astonishing_potential/comments
https://m.bilibili.com/video/BV1tX4y1B7N2?buvid=XUF8122FA858BB6688FE22061D01AA84AFA0D&is_story_h5=false&mid=ZAPNM99mpGMeQkSHZT1MlQ%3D%3D&p=1&plat_id=114&share_from=ugc&share_medium=android&share_plat=android&share_session_id=19ff6338-5ebe-4265-af0d-1f1a3897fe9c&share_source=WEIXIN&share_tag=s_i&timestamp=1682083913&unique_k=j1G29Mx&up_id=128542187

万字揭秘OpenAI成长史：一度被谷歌“吊打”，还和马斯克搞“决裂”   https://mp.weixin.qq.com/s/FT8LBEj7C35CIYl_tiMwPA

信息爆炸的 10 篇 AGI 访谈，我们从中整理了 14 个关键问题｜GGView   https://mp.weixin.qq.com/s/-qGb6G9IV8alHi_VuilPtA


Copy to China难以复现，中国的大模型机会在何处  xianxingziben   https://mp.weixin.qq.com/s/LpRnjxR34o9bru_ZleBMQA

AI教父Hinton最新采访万字实录：ChatGPT和AI的过去现在与未来   https://mp.weixin.qq.com/s/jHIJrCDLdnVd3XNh3zkVIQ
AI困境  https://mp.weixin.qq.com/s/wf8pKWyt6tS-3MS4Ivm3gg

马维英：AI与新科学  https://mp.weixin.qq.com/s/8kKRR8bRfVfWWbQ0J33e2Q

张亚勤：AI大模型时代   https://mp.weixin.qq.com/s/kiRbzCSheItksX3wWMnc7Q

对话王小川：人类进入AI新时代  https://mp.weixin.qq.com/s/KbBrsaN-QdoXX6BzGlz-xg

腾讯研究院  ChatGPT原创研究  https://mp.weixin.qq.com/mp/appmsgalbum?action=getalbum&__biz=MjM5OTE0ODA2MQ==&scene=1&album_id=2899519163906555904&count=3#wechat_redirect

阿里云用三颗子弹击穿To B围城  https://mp.weixin.qq.com/s/rrOrLvXTfa5FOUDPPZ1x0A

昆仑万维：大模型对中国公司是一次很好的机会：https://mp.weixin.qq.com/s/b1HC8L_5mD2AhJcJ4YWHsQ
澜码科技周健：AI大模型进一步释放自动化价值：https://mp.weixin.qq.com/s/1iVsyAmFQJxh8na_JoS-Zw

对话王慧文：AGI这么伟大的事情，谁做成了我都会鼓掌   https://mp.weixin.qq.com/s/T41ZQ_bboz_0JknIGKYizg?from=singlemessage&isappinstalled=0&scene=1&clicktime=1683023337&enterid=1683023337

部署像ChatGPT这样的大语言模型，到底要花多少钱：https://mp.weixin.qq.com/s/1F4fQzhQh5sVlP2uGBNlJw

The Age of AI：拾象大模型及OPENAI投资思考：https://mp.weixin.qq.com/s/PDHWfclMVQrS-2MLCbDm0g

GPT面前，AI应用创业的思考框架：https://mp.weixin.qq.com/s/RXgiIb7oqWmTysffMYim9Q

ChatGPT和AI大模型：引领人工智能的范式革命｜一村研究社https://mp.weixin.qq.com/s/niZDRtYlpOtXE63pjBVSng

人工智能 AI 带来了第四次工业革命 https://mp.weixin.qq.com/s/2uH8ylfz0KpnftOHVr29FA

AGI创业机会在哪里，4月上半月10个最具代表性的AI代理与31个新产品速览  https://mp.weixin.qq.com/s/10ZuerTj93ZRpFRJQuNpsw

拾象AI投资图谱：挖掘AIGC军火产业链，颠覆巨头的机会和风险 https://mp.weixin.qq.com/s/bVQYT0QqueGyLwPAppDRtg

首份中国AIGC产业全景报告发布！三大类玩家，四种商业模式，万亿规模市场，还有最值得关注50家企业  https://mp.weixin.qq.com/s/NtLxV313sK6QX1ayD0aT_w

后GPT时代，多模态是最大的机会  https://mp.weixin.qq.com/s/CjwkWqgXFz6FaCqY_AE-Tw

谷歌内部文件遭泄露｜我们没有壁垒，OpenAI也没有  https://mp.weixin.qq.com/s/SdQbWvy2awLTMlH6hFr9mA


https://mp.weixin.qq.com/s/zgHCbRpi-V9gb5wlboTlbQ
https://mp.weixin.qq.com/s/9kWgXxpRD7JFb4dR7fCjoQ
https://mp.weixin.qq.com/s/QHo5s0QykvUG6RJds6mN9w
https://mp.weixin.qq.com/s/1DxOb2p-jM09acbA0Lrxug

我是怎样用一周时间研究 ChatGPT 的？ https://mp.weixin.qq.com/s/obVI3ENpMgaq4AKZs6Hw1w

前幕布产品负责人的总结：https://gofurther.feishu.cn/docx/Enofdl25BotoVrxth8ec4rNBn5c?login_redirect_times=1&scene=multi_page&sub_scene=message

健康学习到150岁 - 人体系统调优不完全指南  https://mp.weixin.qq.com/s/7hV9qkaBTAK6JfZbdLM4OA




