# 掌握故事，把视觉外包给 AI

<!-- markdownlint-disable MD033 MD013 MD060 -->

[《永不发送幻灯片》](https://martinfowler.com/articles/never-send-slides/)系列文章

<i>AI 可以生成你的幻灯片和视频，但只有在你已经把叙事（narrative）敲定之后，它的表现才最好。
把叙事写成演讲稿或脚本，就能给 AI 一个严格的设计依据——这与配音或镜头前的独白约束 AI 生成动态图形视频的方式如出一辙。
如果没有这样的纪律，一次性地把整个流程交给 AI，只会产生泛泛而谈、文字堆砌的幻灯片和听起来貌似合理、实际上空洞的废话。
掌握叙事，把视觉交给 AI 来处理。</i>

|[Sumeet Gayathri Moghe](https://www.asyncagile.org)| |
|:---------------------------------------------|--------------------------------------------:|
|<img src="img/sumeet.webp" width="30%" alt=""/> | Sumeet 是 Thoughtworks 的全球文化与组织设计负责人。在此之前，他作为一名软件技术专家工作了二十多年，担任过业务分析师、产品经理和转型顾问。 |
| [原文](https://martinfowler.com/articles/never-send-slides/owning-the-story.html) |2026/12/17|

内容

* [掌握叙事](#掌握叙事)
* [写下你的演讲稿](#写下你的演讲稿)
* [脚本界定了 AI 的交付范围](#脚本界定了-ai-的交付范围)
* [配音为 AI 视频提供骨架](#配音为-ai-视频提供骨架)
* [不能直接让 AI 一次性搞定吗？](#不能直接让-ai-一次性搞定吗)
* [致谢](#致谢)
* [重要修订](#重要修订)

---

最近参加一个活动时，我注意到许多演讲者都在使用 AI 生成的幻灯片。
我怎么知道的？嗯，许多演讲者都承认自己用 AI 做幻灯片。
有些人对未经核实的内容或与演讲无关的幻灯片表示歉意。
还有许多幻灯片带有文字堆砌的 “被 PowerPoint 淹没”（death by PowerPoint）式的设计美学——这正是滥用 AI 的一个典型特征。

不过，我并不喜欢用 AI 做幻灯片。
手工制作幻灯片虽然缓慢，却让我以一种切身的方式与叙事互动。
在制作幻灯片的过程中，我会不断质疑并打磨叙事。
等我把幻灯片做完时，我对自己计划要讲的内容已经充满信心。
用 AI 生成幻灯片，会剥夺我这种[认知挣扎](https://www.asyncagile.org/blog/dont-delegate-the-cognitive-struggle)。
如果你也喜欢用我这样的方式与叙事互动，我建议你手工制作幻灯片。

话虽如此，如果你想把幻灯片或视频的制作委托给 AI，这里有一个行之有效的做法。

## 掌握叙事

在[《Presentation Patterns》](https://www.oreilly.com/library/view/presentation-patterns-techniques/9780132963381/)一书中，Ford、McCollough 和 Schutta 描述了[Fourthought 模式](https://presentationpatterns.com/glossary/#fourthought)，它与我所说的[敲定叙事](https://martinfowler.com/articles/never-send-slides/nail-your-narrative.html)不谋而合。
作者描述了制作幻灯片组时经历的四个创意阶段：

* 捕捉非结构化的想法；
* 把想法组织成一个序列；
* 舍弃非本质的想法，让故事保持锋利；
* 最后一步，把提纲转化为幻灯片组。

Ford 等人建议尽可能晚地使用幻灯片软件。
为了说明这一点，他们描述了 Neal 在 2010 年 RailsConf 的主题演讲：他花了数月时间在脑图和提纲上工作，直到演讲前 24 小时才开始制作幻灯片。

> 制作演讲本身并不难：所有难题都已经在漫长的设计阶段中解决了。
> 他最终为 45 分钟的演讲准备了 108 张幻灯片，它们衔接得很好，准确传达了他想要表达的信息。
>
> <p align="right">—— Ford、McCollough 和 Schutta</p>

敲定叙事是演讲设计中最难的部分。
一旦叙事敲定，你就应该能够在没有幻灯片的情况下讲好你的故事。
然后，你可以把幻灯片用作演讲的[互补视觉通道](https://martinfowler.com/articles/never-send-slides/slide-principles.html#UseSlidesAsAComplementaryVisualChannel)，并[与你的演讲紧密耦合](https://martinfowler.com/articles/never-send-slides/slide-principles.html#CoupleSlidesTightlyWithTheSpeaker)。

但是，AI 无法钻进你的脑子里，弄清楚你想要说什么。
那么，如何让一个概率性系统为你设计呢？这时，旁白脚本就能派上用场了。

## 写下你的演讲稿

当你对叙事感到满意后，把它写成一篇演讲稿。
写下你如果没有幻灯片、要就这个主题发表讲话会说什么。
[叙事写作技巧](https://martinfowler.com/articles/never-send-slides/nail-your-narrative.html#Narrative-basedWriting)是这一步的绝佳前置步骤。

一篇写得好的演讲稿有很多好处。
它可以帮助你控制演讲时长。
按标准语速计算，一篇 1,500 个词的演讲稿大约需要 10 分钟。
考虑到墨菲定律，把时间翻倍，按 20 分钟预算。
词越多，时间越长。

朗读和排练演讲稿也有助于检验你想法的连贯性。
如果你的想法在没有幻灯片的情况下也说得通，强大的视觉效果很可能还会提升你的演讲。

最后，一篇写好的演讲稿为 AI 生成幻灯片提供了一个严格的规格说明。
我将用一个例子来说明这一点。

## 脚本界定了 AI 的交付范围

> 译注：接下来的很多链接需要访问 youtube, github 和 google。

下面是一段关于头脑风暴弊端的视频演讲：[《反对头脑风暴》（The case against brainstorming）](https://www.youtube.com/watch?v=Ynzgiu5OuO0)。

我通过下载字幕，从这段视频中提取了演讲部分。
这里是包含完整脚本的 Google 文档：[头脑风暴视频的旁白脚本](https://docs.google.com/document/d/1a9oq0zt_apXHojPdps-jL43MHRDV1BwWLCD_Ytmx0mI/preview)。

然后，我把字幕提供给 Claude，要求它生成一副让我能够控制知识传递节奏的幻灯片组。
我还要求 Claude 加入清晰的演讲者备注。
在这一段之后，你会看到 AI 的 “净室” 实现。
我没有给它提供任何视觉参考。
它使用了 PowerPoint 的动画构建（builds）和切换效果，所以你需要下载文件才能看到播放效果：[下载 AI 生成的幻灯片组（无视觉参考，66 张幻灯片，155 处动画构建和切换）](https://drive.google.com/uc?export=download&id=1NQv1opZJCgkrMX5J_ndcyr2iuySrHxbH)。

请注意输出的几个特点。
你会注意到，与 “根据这份文档给我做一副幻灯片” 这类提示词生成的典型文字堆砌型幻灯片不同，这些幻灯片是[极简主义](https://martinfowler.com/articles/never-send-slides/slide-principles.html#PractiseMinimalismByDefault)的。
它有 66 张幻灯片和 155 处动画构建与切换——这对于标准演讲幻灯片组来说非常不典型。
Claude 还留下了一些占位符，这样我可以在特定幻灯片上添加图片。
这是一个很好的起点，可以在此基础上手工微调幻灯片组。

你可以更进一步，给 AI 提供媒体素材。
当我把脚本与一包图片搭配在一起时，Claude 制作了下面的幻灯片。
这也是对 AI 施加另一层创意控制的方式。
下面的幻灯片组有 61 张幻灯片和 107 处动画构建与切换：[下载 AI 生成的幻灯片组（用精选图片约束，61 张幻灯片，107 处动画构建和切换）](https://drive.google.com/uc?export=download&id=1f7JI0v273N-C9Pw7s5eoj3_tK4DMZKR4)。

你还会注意到，两副幻灯片组都遵循了 Thoughtworks 的品牌指南，因为我在开始时就设定了这一设计约束。
这又是一个给 AI 的设计约束。
如果你想试试这种制作幻灯片的方法，可以使用[这个技能](https://github.com/sumeetgayathri/never-send-the-slides/raw/main/downloads/)，在 Claude Code 中使用它。
给它你的脚本，提供你的风格指南，它就会输出一个可以手工改进的 Keynote 或 PowerPoint 演示文稿。

## 配音为 AI 视频提供骨架

正如脚本约束着 AI 生成的幻灯片一样，配音或镜头前独白（连同相应的字幕文件）也可以约束 AI 生成的动态图形。
让我们继续用上面的例子。
下面是当我把配音录音和字幕交给 Claude 时，它创建的 “净室” 视频：[观看 AI 生成的视频（由配音和字幕生成，净室版本）](https://drive.google.com/file/d/11Sa0tK1RKZiOWufxpBCAFW2MfVP8M1Mp/preview)。

当我用自己精选的视觉素材约束 Claude，并要求它遵循 Thoughtworks 的品牌时，输出的效果进一步提升：[观看 AI 生成的视频（用精选视觉素材和 Thoughtworks 品牌约束）](https://drive.google.com/file/d/1Y30e7P5ijJfwIJg6qr14gQuKLVFFcoNu/preview)。
我的图表。我的视觉概念。AI 只是帮我把它们全部动画化。

生成动态图形驱动的视频通常需要数小时，所以我很欢迎能够用 AI 制作这类视频。
我为此类项目创建了一个[技能](https://github.com/sumeetgayathri/never-send-the-slides/raw/main/downloads/)，供你使用。
给它你的出镜讲话或配音，最好再提供一个字幕文件。
它会向你索取风格指南，并使用 [Hyperframes](https://hyperframes.heygen.com/) 或 [Remotion](https://www.remotion.dev/) 框架生成视频。
这些框架的妙处在于，它们用 HTML 和 React 等 Web 技术以程序化的方式生成视频。
无论是通过它们的 Web 编辑器，还是提示 AI 编辑项目中的特定场景，你都可以完全控制颜色、形状和插图。

## 不能直接让 AI 一次性搞定吗？

我分享给你的这些技能做了不少工作。
理论上，你可以让它们做得更多。
例如，你可以给它们一份粗糙的文档，让它们为你构建叙事和脚本，然后放手让它们自行生成幻灯片和视频。
但我不推荐这样做，原因有几个。

先来说说幻灯片演讲。
如果你不在意花时间在叙事上，也许你对这个话题本身也不太在意。
在这种情况下，你也许更应该把演讲委托给一个真正关心这个话题的人。
这个世界已经不需要再多一位演讲者了——他有更好的事情可做，却不愿意敲定自己的叙事。

当你把一份冗长的文档或凌乱的转录文本提供给 AI，又不约束幻灯片风格时，你经常会得到像下面这样文字堆砌的幻灯片。
只要把这样的幻灯片放出来，没有人能抵抗提前阅读的冲动。
在你说出第一句话之前，观众就已经把你的叙事偷走了。
作为演讲者，你难道不希望掌控叙事吗？

<img src="./img/ineffective-slide.jpg" width="100%" /><br/>
*Figure 1：让 AI 一次性生成幻灯片，往往会得到这样的输出。*

对于视频，你可以一次性走完整个流程，但要记住，AI 倾向于生成听起来合理、却毫无意义的文本。
如果你不在叙事上施加创意控制，你可能会得到一些好看的废话。
这个世界也同样需要更少的废话。

即使 AI 的叙事是扎实的，我也不推荐在 AI 生成的动态图形旁边使用 AI 形象、AI 生成的画面或合成语音。
除非你能接触到像 [Seedance](https://seed.bytedance.com/en/seedance) 这样顶级的模型，否则 AI 的音频和视频听起来就不真实。
如果你足够在意一个话题，我建议你亲自为它配音或出镜。
没有什么比一个真人来讲自己在意的话题更真实的了。

当然，如果真实性并不重要，你也可以尽情使用合成媒体。
但要记住——你投入沟通的努力，传递的正是你在意这件事的信号。
如果你不愿意把自己的声音或脸放在分享的视频里，你向观众传递的信号是什么？

如果你害羞，不想出镜，可以避开视频，只用简单的配音。
人类的不完美，往往胜过 AI 语音的令人不安的完美。
如果你面向全球观众，封闭字幕（closed captions）可以帮助其他人理解你的口音。
有办法在不损害理解性的前提下保留人味。

就像 AI 编程对有技能的工程师最有用一样，AI 生成的幻灯片和视频对有技能的演讲者最有用。
本文是[这一系列文章](https://martinfowler.com/articles/never-send-slides/)的一个支线，这一系列文章将帮助你培养演讲技能。
一旦你掌握了这些技能，你就能获得信心，去在创意方向上引导 AI，并摸索出 AI 在你的创意工作流程中的位置。

最后，我想说的是——AI 可以用幻灯片和动画把你的故事带到生活中，但那是你的故事。
掌握叙事，让它来驱动 AI。

## 致谢

Gayathri Moghe 审阅了本文最早的草稿，并帮助我塑造了所分享的示例。
Anuroop Krishnan 也审阅了一份草稿，给了我宝贵的反馈。

我使用 Grammarly 对这篇文章进行了校对和编辑。
Claude 帮我把本文所分享的技能打包好。

## 重要修订

2026/12/17：初稿
