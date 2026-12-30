# 本体开发 101：创建你的第一个本体指南

<!-- markdownlint-disable MD033 MD013 -->

> **原文标题**：Ontology Development 101: A Guide to Creating Your First Ontology
> <br/><br/>
> **作者**：Natalya F. Noy、Deborah L. McGuinness
> <br/><br/>
> **机构**：斯坦福大学（Stanford University），美国加利福尼亚州斯坦福，94305
> <br/><br/>
> **联系方式**：<noy@smi.stanford.edu>、<dlm@ksl.stanford.edu>
> <br/><br/>
> **原文出处**：斯坦福知识系统实验室技术报告 KSL-01-05、斯坦福医学信息学技术报告 SMI-2001-0880，2001 年 3 月
> <br/><br/>
> **原文链接**：[https://protege.stanford.edu/publications/ontology_development/ontology101-noy-mcguinness.html](https://protege.stanford.edu/publications/ontology_development/ontology101-noy-mcguinness.html)
> <br/><br/>
> **权属说明**：本指南由作者发布于斯坦福大学 Protégé 项目网站，作为本体建模的公开教学材料；Protégé 为斯坦福大学的商标。

<!-- markdownlint-disable MD028 -->
> **译注**：本文是本体工程领域被引用最广的入门指南之一，其提出的 "能力问题"（competency questions）、
> "自上而下/自下而上/混合" 类层次开发策略，以及 "没有唯一正确的建模方式" 等主张，已成为本体开发的通行实践。
> 本文的示例本体（葡萄酒与食物）沿用自描述逻辑知识表示系统 CLASSIC 的经典教程，并以 Protégé-2000 作为编辑环境。
> 原文含 9 幅 Protégé-2000 界面截图（对应原网页文件 image002.jpg—image018.gif），截图由原文页面下载并按 PNG 格式重新编码后置于 `img/` 目录，
> 文件名遵循 `img/ontology101-figure-N.png` 约定，供引用与离线阅读。

<a id="sec-1"></a>

## 1. 为什么要开发本体？

近年来，本体的开发——即对某一领域中术语及其相互关系的显式形式化规约（explicit formal specifications，Gruber 1993）——
已从人工智能实验室的研究领域走向领域专家的桌面。本体在万维网上已变得十分常见。
网上的本体涵盖了从对网站进行分类的大型分类体系（如 Yahoo!），到对商品及其特性进行分类的目录（如 Amazon.com）。
万维网联盟（W3C）正在制定资源描述框架（Resource Description Framework, RDF；Brickley 与 Guha 1999），
这是一种用于在网页上编码知识的语言，使检索信息的电子智能体能够理解这些知识。
美国国防高级研究计划局（DARPA）正与 W3C 合作，通过为 RDF 扩展表达能力更强的构造，制定 DARPA 智能体标记语言（DARPA Agent Markup Language, DAML），
其目标是促进智能体在 Web 上的交互（Hendler 与 McGuinness 2000）。
如今许多学科都在开发标准化本体，供领域专家共享并标注本领域的信息。
例如，医学领域已产出大型、标准化、结构化的词表，如 SNOMED（Price 与 Spackman 2000）以及统一医学语言系统（Unified Medical Language System, UMLS）的语义网络（Humphreys 与 Lindberg 1993）。
宽泛的通用本体也在涌现。例如，联合国开发计划署与邓白氏公司（Dun & Bradstreet）联合开发了 UNSPSC 本体，为产品与服务提供术语体系（[www.unspsc.org](http://www.unspsc.org)）。

本体为需要在某一领域内共享信息的研究者定义了一套公共词汇表。
它包含对该领域中基本概念及其相互关系的、机器可解释的定义。

那么，人们为什么要开发本体？其中一些理由是：

- 在人或软件智能体之间共享对信息结构的共同理解；
- 使领域知识可被复用；
- 使领域假设显式化；
- 将领域知识与操作知识分离；
- 对领域知识进行分析。

**在人或软件智能体之间共享对信息结构的共同理解**，是开发本体最常见的目标之一（Musen 1992；Gruber 1993）。
例如，假设若干不同的网站都包含医学信息或提供医疗电子商务服务。
如果这些网站共享并发布它们共同使用的同一套底层术语本体，那么计算机智能体就能从这些不同站点抽取并聚合信息。
智能体可利用这些聚合信息来回答用户查询，或将其作为其他应用的输入数据。

**使领域知识可被复用**，是近年来本体研究激增的驱动因素之一。
例如，许多不同领域的模型都需要表示时间这一概念。
这种表示包括时间区间、时刻、时间的相对度量等概念。
如果某一组研究者详细开发了这样的本体，其他研究者便可以直接将其复用到自己的领域。
此外，如果我们需要构建一个大型本体，可以集成若干描述该大型领域各部分的既有本体。
我们还可以复用某个通用本体（如 UNSPSC 本体），并对其扩展以描述我们所关注的领域。

**将实现背后的领域假设显式化**，使得当我们的领域知识发生变化时，可以容易地修改这些假设。
如果把关于世界的假设硬编码（hard-coding）在编程语言代码中，这些假设不仅难以查找与理解，而且难以修改，对于不具备编程专长的人尤其如此。
此外，领域知识的显式规约对于那些必须学习领域中术语含义的新用户也很有用。

**将领域知识与操作知识分离**，是本体另一个常见用途。
我们可以描述 "按给定规格由部件配置产品" 这一任务，并实现一个与该产品及其部件本身无关的配置程序（McGuinness 与 Wright 1998）。
随后我们可以开发一个关于 PC 部件及其特性的本体，并将该算法应用于按单配置 PC。
如果把一个电梯部件本体 "喂" 给同一算法，我们也能用它来配置电梯（Rothenfluh 等 1996）。

只要具备术语的声明式规约，就能**对领域知识进行分析**。
在尝试复用既有本体并对其进行扩展时，对术语的形式化分析尤其有价值（McGuinness 等 2000）。

领域本体本身往往并非目的。开发本体类似于为其他程序定义一组数据及其结构。
问题求解方法、领域无关的应用以及软件智能体，都把本体以及基于本体构建的知识库当作数据来使用。
例如，本文开发了一个关于葡萄酒、食物以及葡萄酒与菜肴恰当搭配的本体。
该本体随后可作为一套餐厅管理工具中若干应用的基础：一个应用可以为当日菜单生成葡萄酒推荐，或回答服务员与顾客的查询；
另一个应用可以分析酒窖的库存清单，并建议应扩充哪些葡萄酒品类、以及为即将推出的菜单或菜谱应采购哪些具体酒款。

## 关于本指南

本指南基于我们在使用 Protégé-2000（Protege 2000）、Ontolingua（Ontolingua 1997）与 Chimaera（Chimaera 2000）等本体编辑环境方面的经验。
在本指南中，我们使用 Protégé-2000 来构建示例。

本指南通篇使用的葡萄酒与食物示例，松散地基于一篇描述 CLASSIC 的论文中所给出的示例知识库——
CLASSIC 是一个基于描述逻辑（description logics）方法的知识表示系统（Brachman 等 1991）。
CLASSIC 教程（McGuinness 等 1994）进一步发展了该示例。
Protégé-2000 与其他基于框架（frame-based）的系统以声明式方式描述本体，即显式说明类层次是什么、以及个体属于哪些类。

本指南中的一些本体设计思想源自面向对象设计文献（Rumbaugh 等 1991；Booch 等 1997）。
然而，本体开发不同于面向对象程序设计中的类与关系设计。
面向对象程序设计主要以类上的方法为中心——程序员依据类的**操作特性**作出设计决策，
而本体设计者依据类的**结构特性**作出设计决策。
因此，本体中的类结构及类间关系，与一个面向对象程序中类似领域的结构并不相同。

要涵盖本体开发者可能需应对的全部问题是不可能的，本指南也不试图解决所有问题。
我们只尝试提供一个起点：一份能够帮助新本体设计者开发本体的初步指南。
在本指南末尾，我们推荐了几处可供查阅的资料出处，以便领域确有需要时，查找关于更复杂结构与设计机制的解释。

最后，并不存在唯一正确的本体设计方法学，我们也并未试图定义一种。
这里提出的思想，是我们在自己的本体开发经验中发现有用的那些。
在本指南末尾，我们给出了一份关于其他方法学的参考文献列表。

<a id="sec-2"></a>

## 2. 本体中有什么？

人工智能文献中包含许多关于本体的定义，其中不少相互矛盾。
就本指南的目的而言，**本体**是对某一论域（domain of discourse）中概念的形式化、显式描述，
包括**类**（classes，亦称概念 concepts）、描述各概念特征与属性的**属性**（properties，亦称槽 slots 或角色 roles），
以及施加于槽的**约束**（facets，亦称角色约束 role restrictions）。
本体与一组类的**个体实例**（individual instances）共同构成一个**知识库**（knowledge base）。
实际上，本体在哪里结束、知识库从哪里开始，二者之间只有一线之隔。

> **译注**：原文对 property 与 slot 基本混用，本译文统一译为 "槽"（与 "属性" 同义）；facet 译为 "约束"。

类是大多数本体的焦点。类描述领域中的概念。
例如，"葡萄酒"（wines）这个类表示所有的葡萄酒；具体的酒款则是该类的实例。
你阅读本文时面前杯中的波尔多（Bordeaux）葡萄酒，就是波尔多葡萄酒类的一个实例。
一个类可以有**子类**（subclasses），表示比其超类更具体的概念。
例如，我们可以把 "所有葡萄酒" 这个类划分为红葡萄酒、白葡萄酒与桃红葡萄酒；
另一种划分方式是把 "所有葡萄酒" 划分为起泡酒与非起泡酒。

**槽**（slots）描述类与实例的属性：拉菲古堡波雅克（Château Lafite Rothschild Pauillac）葡萄酒的酒体饱满（full body），
由拉菲古堡酒庄（Château Lafite Rothschild winery）生产。
本例中有两个描述该酒款的槽：取值为 full 的槽 `body`（酒体），以及取值为 "拉菲古堡酒庄" 的槽 `maker`（生产者）。
在类的层面上，我们可以说 `Wine` 类的实例将拥有描述其风味（flavor）、酒体（body）、含糖量（sugar level）、生产者（maker）等的槽。[1](#note-1)

<div style="border-left:3px solid #d0d7de;padding:2px 0 2px 12px;color:#888;">
<a id="note-1"></a><b>[1]</b> 我们把类名首字母大写，槽名以小写字母开头。我们还对示例本体中的所有术语使用等宽（typewriter）字体。
</div><br/>

`Wine` 类及其子类 `Pauillac` 的所有实例，都有一个 `maker` 槽，其取值是 `Winery` 类的一个实例（图 1）。
`Winery` 类的所有实例都有一个 `produces` 槽，它指向该酒庄所生产的所有葡萄酒（即 `Wine` 类及其子类的实例）。

从实践角度看，开发本体包括：

- 在本体中定义类；
- 将类安排为分类学（子类—超类）层次结构；
- 定义槽并描述这些槽的允许取值；
- 为实例填写槽的取值。

随后，我们可以通过定义这些类的各个个体实例、填写具体的槽取值信息与附加的槽约束，来创建一个知识库。

<img src="img/ontology101-figure-1.png" width="60%" alt=""/><br/>
**图 1.** 葡萄酒领域中的一些类、实例及其相互关系。图中以黑色表示类，以红色表示实例。
直接连线表示槽，内部连线（如 instance-of 与 subclass-of）表示实例关系与子类关系。

<a id="sec-3"></a>

## 3. 一个简单的知识工程方法

如前所述，并不存在唯一 "正确" 的本体开发方式或方法学。
这里我们讨论需要考虑的一般性问题，并提供一种可能的开发流程。
我们描述一种迭代式的本体开发方法：先对本体做一次粗略的初稿，随后不断修订并细化演进中的本体、补充细节。
在此过程中，我们讨论设计者需要作出的建模决策，以及不同方案的优点、缺点与影响。

首先，我们要强调几条在本指南中将反复引用的本体设计基本规则。
这些规则看起来可能相当教条，但在许多情况下确实有助于作出设计决策。

1. <ins>不存在唯一正确的领域建模方式</ins>——总存在若干可行方案。
最佳方案几乎总是取决于你设想中的应用以及预期中的扩展。
2. <ins>本体开发必然是一个迭代过程。</ins>
3. <ins>本体中的概念应贴近所关注领域中的对象（物理的或逻辑的）及其相互关系。
这些概念极可能是描述该领域的句子中的名词（对象）或动词（关系）。</ins>

也就是说，确定我们将把本体用于什么用途、本体应有多详细或多概括，将指导后续许多建模决策。
在若干可行方案中，我们需要判断哪一种对预期任务更有效、更直观、更易扩展、更易维护。
我们还需记住，本体是关于现实世界的模型，本体中的概念必须反映这一现实。
在定义了本体的初始版本之后，我们可以通过在应用或问题求解方法中使用它、或与领域专家讨论它（或两者兼行）来评估与调试本体。
因此，我们几乎必然需要修订初始本体。这种迭代设计过程很可能将贯穿本体的整个生命周期。

<a id="step-1"></a>

### 步骤 1. 确定本体的领域与范围

我们建议从定义本体的领域与范围开始开发本体。也就是说，回答以下几个基本问题：

- <ins>本体将覆盖什么领域？</ins>
- <ins>我们将把本体用于什么用途？</ins>
- <ins>本体的信息应能回答哪些类型的问题？</ins>
- <ins>谁会使用与维护本体？</ins>

这些问题的答案可能在本体设计过程中发生变化，但在任何给定时刻，它们都有助于限制模型的范围。

考虑我们前面提到的葡萄酒与食物本体。食物与葡萄酒的表示就是该本体的领域。
我们计划将该本体用于推荐葡萄酒与食物良好搭配的应用。

自然，描述不同葡萄酒类型、主要食物类型、以及葡萄酒与食物良好搭配与不良搭配的概念，都会出现在我们的本体中。
与此同时，本体不太可能包含酒庄库存管理或餐厅员工管理的概念，尽管这些概念与葡萄酒和食物的概念有一定关联。

如果我们设计的本体将用于辅助对葡萄酒杂志文章进行自然语言处理，那么在本体中包含概念的同义词与词性信息可能很重要。
如果本体将用于帮助餐厅顾客决定点哪种葡萄酒，我们需要包含零售价格信息。
如果它用于帮助葡萄酒买主为酒窖备货，那么批发价格与可获取性可能是必需的。
如果维护本体的人用与本体使用者不同的语言来描述该领域，我们可能需要提供语言之间的映射。

#### 能力问题

<ins>确定本体范围的方法之一，是草拟一份列表，列出基于该本体的知识库应能回答的问题，
即**能力问题**（competency questions；Gruninger 与 Fox 1995）。</ins>
这些问题随后将充当试金石：本体是否包含足够的信息来回答这类问题？
这些答案是否需要特定层次的细节，或需要对特定领域作特定的表示？
<ins>这些能力问题只是草图，无须穷尽。</ins>

在葡萄酒与食物领域，可能的能力问题如下：

- 选择葡萄酒时，我应考虑哪些葡萄酒特性？
- 波尔多是红葡萄酒还是白葡萄酒？
- 赤霞珠（Cabernet Sauvignon）与海产搭配是否合适？
- 搭配烤肉时最好的葡萄酒选择是什么？
- 葡萄酒的哪些特性会影响它与某道菜的适配性？
- 某款酒的香气（bouquet）或酒体会随年份变化吗？
- 纳帕仙粉黛（Napa Zinfandel）的哪些年份表现良好？

从这份问题清单可以看出，本体将包含关于各种葡萄酒特性与类型、年份（好年份与差年份）、
对选择合适葡萄酒有影响的食物分类，以及推荐的葡萄酒与食物搭配等信息。

<a id="step-2"></a>

### 步骤 2. 考虑复用既有本体

几乎总是值得考虑别人做过什么，并检查我们是否能针对自己的特定领域与任务对既有来源加以细化与扩展。
如果我们的系统需要与其他已经采用特定本体或受控词表的应用交互，那么复用既有本体可能就是一项要求。
<ins>许多本体已经以电子形式存在，可以导入你所使用的本体开发环境。</ins>
本体以何种形式体系表达往往并不重要，因为许多知识表示系统都能导入与导出本体。
即便某个知识表示系统无法直接处理某种特定形式体系，把一个本体从一种形式体系转换为另一种通常也并不困难。

Web 上与文献中都有可复用本体的库。
例如，我们可以使用 Ontolingua 本体库（[www.ksl.stanford.edu/software/ontolingua](http://www.ksl.stanford.edu/software/ontolingua/)）或 DAML 本体库（[www.daml.org/ontologies](http://www.daml.org/ontologies/)）。
此外还有一些可公开获取的商业本体，如 UNSPSC（[www.unspsc.org](http://www.unspsc.org)）、RosettaNet（[www.rosettanet.org](http://www.rosettanet.org)）与 DMOZ（[www.dmoz.org](http://www.dmoz.org)）。

例如，法国葡萄酒的知识库可能已经存在。如果我们能导入该知识库及其所基于的本体，
那么我们不仅会得到法国葡萄酒的分类，还会得到用于区分与描述葡萄酒的葡萄酒特性分类的初稿。
葡萄酒特性清单可能已经可以从 [www.wines.com](http://www.wines.com) 等商业网站获得，顾客正是借助这些清单来购买葡萄酒。

不过，为便于讲解，本指南将假设不存在相关的既有本体，并从零开始开发本体。

<a id="step-3"></a>

### 步骤 3. 列举本体中的重要术语

<ins>把我们将要陈述、或需要向用户解释的所有术语列成一份清单，是很有用的。</ins>
我们希望谈论哪些术语？这些术语具有哪些属性？我们希望就这些术语说些什么？
例如，重要的葡萄酒相关术语将包括：葡萄酒、葡萄、酒庄、产地、葡萄酒的颜色、酒体、风味与含糖量；
不同种类的食物，如鱼与红肉；葡萄酒的子类型，如白葡萄酒，等等。
起初，重要的是获得一份全面的术语清单，而不必担心这些术语所表示的概念之间的重叠、术语之间的关系、
概念可能具有的任何属性，也不必担心这些概念究竟是类还是槽。

接下来的两步——开发类层次与定义概念（槽）的属性——紧密交织在一起。
很难先做完其中一步再做另一步。通常的做法是：先在层次中创建若干概念的定义，然后继续描述这些概念的属性，如此往复。
这两步也是本体设计过程中最重要的两步。
这里我们先简要描述它们，然后在接下来的两节中讨论需要考虑的更复杂的问题、常见陷阱、需要作出的决策等。

<a id="step-4"></a>

### 步骤 4. 定义类与类层次

开发类层次有若干可行方法（Uschold 与 Gruninger 1996）：

- **自上而下的开发过程**（top-down）：先定义领域中最一般的概念，随后对这些概念进行特化。
  例如，我们可以先为 `Wine` 与 `Food` 这两个一般概念创建类；
  然后通过创建 `Wine` 类的一些子类来对其特化：`White wine`、`Red wine`、`Rosé wine`。
  我们还可以进一步对 `Red wine` 类进行分类，例如分为 `Syrah`、`Red Burgundy`、`Cabernet Sauvignon` 等。

- **自下而上的开发过程**（bottom-up）：先定义最具体的类，即层次的叶节点，随后将这些类归组为更一般的概念。
  例如，我们先为 `Pauillac` 与 `Margaux` 葡萄酒定义类；
  然后为这两个类创建一个共同的超类 `Medoc`，而 `Medoc` 本身又是 `Bordeaux` 的子类。

- **组合式开发过程**（combination）：自上而下与自下而上方法的结合：先定义较为显著的概念，然后适当地对其泛化与特化。
  我们可能先取少数顶层概念（如 `Wine`）与少数具体概念（如 `Margaux`），
  再把它们与某个中间层概念（如 `Medoc`）关联起来；
  随后我们可能想生成法国的所有地区葡萄酒类，从而生成一批中间层概念。

图 2 展示了按一般性层次划分的一种可能方式。

<img src="img/ontology101-figure-2.png" width="45%" alt=""/><br/>
**图 2.** `Wine` 分类体系的不同层次：`Wine`、`Red wine`、`White wine`、`Rosé wine` 是更一般的概念，位于顶层；
`Pauillac` 与 `Margaux` 是该层次中最具体的类，位于底层。

<ins>这三种方法中没有任何一种本质上优于其他方法。采用哪种方法很大程度上取决于设计者对领域的个人看法。</ins>
如果开发者对领域持有系统化的自上而下视角，那么采用自上而下方法可能更容易；
而对许多本体开发者而言，组合式方法往往是最容易的，因为 "中层" 概念往往是领域中更具描述性的概念（Rosch 1978）。

如果你倾向于先区分最一般的分类来思考葡萄酒，那么自上而下方法可能更适合你；
如果你更愿意从具体实例入手来建立基础，那么自下而上方法可能更合适。

<ins>无论选择哪种方法，我们通常都从定义类开始。</ins>
从[步骤 3](#step-3)创建的清单中，我们选出那些描述具有独立存在的对象的术语，而非描述这些对象的术语。
这些术语将成为本体中的类，并成为类层次中的锚点。[2](#note-2)
我们通过追问 "某个对象作为一个类的实例，是否必然（即按定义）也是另一个类的实例"，来把类组织为层次化的分类体系。

<div style="border-left:3px solid #d0d7de;padding:2px 0 2px 12px;color:#888;">
<a id="note-2"></a><b>[2]</b> 我们也可以把类视为一元谓词（unary predicates）——只有一个参数的问题。
这里的 "参数" 指谓词中需要填入的空位：下句只需填入对象本身，故只有一个空位。
例如，"该对象是葡萄酒吗？"
一元谓词（即类）与二元谓词（即槽）相对——后者是有两个参数的问题。
例如，"该对象的风味是浓郁的吗？" "该对象的风味是什么？"
</div>

> 若类 A 是类 B 的超类，则 B 的每个实例也是 A 的实例。

换言之，类 B 表示的概念是 A 的一种 "kind of"（一种……）。

例如，每一款黑皮诺（Pinot Noir）葡萄酒必然是红葡萄酒，因此 `Pinot Noir` 类是 `Red Wine` 类的子类。

图 2 展示了 `Wine` 本体类层次的一部分。[第 4 节](#sec-4)详细讨论了定义类层次时需要注意的事项。

<img src="img/ontology101-figure-3.png" width="100%" alt=""/><br/>
**图 3.** `Wine` 类的槽以及这些槽的 facets（约束）。`maker` 槽旁的 "I" 图标表示该槽具有逆槽（见 [5.1 节](#sec-5-1)）。

<a id="step-5"></a>

### 步骤 5. 定义类的属性——槽

> **译注**：本文早于 OWL（2001 年 vs OWL 1.0 于 2004 年成为 W3C 推荐标准），
> 故通篇使用框架系统的 "槽"（slot）而非 OWL 的属性二分法。
> 按取值类型（facet）可作如下对应：取值类型为 Instance 的槽对应 owl:ObjectProperty，
> 取值类型为 String、Number、Boolean 或 Enumerated 的槽对应 owl:DatatypeProperty；
> 逆槽对应 owl:inverseOf（仅适用于对象属性）；默认值在 OWL 中无对应构件。

仅有类不足以提供回答[步骤 1](#step-1) 中能力问题所需的信息。
在定义了一些类之后，我们必须描述概念的内部结构。

我们已经从[步骤 3](#step-3) 创建的术语清单中选出了类，其余术语大多很可能是这些类的属性。
这些术语例如包括：葡萄酒的颜色、酒体、风味与含糖量，以及酒庄的产地。

对于清单中的每个属性，我们必须确定它描述的是哪个类。这些属性成为附着于类的槽。
于是，`Wine` 类将拥有以下槽：`color`、`body`、`flavor` 与 `sugar`；而 `Winery` 类将拥有 `location` 槽。

一般而言，有若干类对象属性可以成为本体中的槽：

- "内在" 属性（intrinsic properties），如葡萄酒的风味；
- "外在" 属性（extrinsic properties），如葡萄酒的名称及其来自的产区；
- 部分（parts），若对象具有结构；这些部分既可以是物理 "部分"，也可以是抽象 "部分"（例如一餐中的各道菜）；
- 与其他个体的关系，即类的各个体成员与其他项之间的关系
  （例如葡萄酒的 `maker`，表示某款酒与某酒庄之间的关系；以及酿造该酒的 `grape`（葡萄品种））。

因此，除前面已识别的属性外，我们还需向 `Wine` 类添加以下槽：`name`、`area`、`maker`、`grape`。
图 3 展示了 `Wine` 类的槽。

一个类的所有子类都会 **继承** 该类的槽。
例如，`Wine` 类的所有槽都将被 `Wine` 的所有子类继承，包括 `Red Wine` 与 `White Wine`。
我们再向 `Red Wine` 类添加一个附加槽 `tannin level`（单宁含量：低、中、高）。
`tannin level` 槽将被所有表示红葡萄酒的类（如 `Bordeaux` 与 `Beaujolais`）继承。

槽应当附着在能够具有该属性的最一般的类上。
例如，葡萄酒的 `body` 与 `color` 应附着于 `Wine` 类，因为它是实例将具有酒体与颜色的最一般类。

<a id="step-6"></a>

### 步骤 6. 定义槽的约束（facets）

> **译注**：步骤 6 的 facet 是框架系统的说法，OWL 2（2009 年成为 W3C 推荐标准，第二版 2012 年）
> 并未采用这一词汇。基数对应 owl:cardinality / owl:minCardinality / owl:maxCardinality
> （若需同时限定取值的类型或类，用带 qualified 的三种形式）。
> 两处需要留意：一是 Enumerated 槽虽属数据属性，但 OWL 2 没有限定其允许取值的构件
> （owl:oneOf 只能枚举个体），如今多用 SHACL（2017 年成为 W3C 推荐标准）的 sh:in；
> 二是 OWL 2 只做推理不做校验，数据违反基数限制只会导致本体不一致，
> 若要 "缺项即报错" 须改用 SHACL 校验。

槽可以具有不同的 facets（约束），用以描述取值类型、允许取值、取值个数（基数，cardinality）以及该槽可取值的其他特征。
例如，`name` 槽（如 "某款葡萄酒的名称"）的取值是一个字符串。
也就是说，`name` 是一个取值类型为 String 的槽。
`produces` 槽（如 "某酒庄生产这些葡萄酒"）可以有多个取值，且取值为 `Wine` 类的实例。
也就是说，`produces` 是一个取值类型为 Instance、允许类为 `Wine` 的槽。

下面我们描述几种常见的 facet。

#### 槽的基数（Slot cardinality）

槽的基数定义一个槽可以有多少个取值。
有些系统只区分单基数（single cardinality，至多允许一个取值）与多基数（multiple cardinality，允许任意个取值）。
葡萄酒的 `body` 将是单基数槽（一款酒只能有一个酒体）；
某特定酒庄生产的葡萄酒，填入 `Winery` 类的多基数槽 `produces`。

有些系统允许指定最小与最大基数，以更精确地描述槽取值的个数。
最小基数为 N 意味着该槽必须至少具有 N 个取值。例如，`Wine` 的 `grape` 槽最小基数为 1：每款酒至少由一种葡萄品种酿成。
最大基数为 M 意味着该槽至多可有 M 个取值。
对单一品种葡萄酒而言，`grape` 槽的最大基数为 1：这类酒只由一种葡萄品种酿成。
有时把最大基数设为 0 也很有用，这一设置表示对某个特定子类而言该槽不能取任何值。

#### 槽的取值类型（Slot-value type）

取值类型这种 facet 描述什么样的取值可以填入该槽。以下是较常见的取值类型：

- **String** 是最简单的取值类型，用于 `name` 这类槽：其取值是一个简单字符串。
- **Number**（有时使用更具体的取值类型 Float 与 Integer）描述取值为数字的槽。例如，葡萄酒的 `price` 可取 Float 类型。
- **Boolean** 槽是简单的 "是—否" 标志。
  例如，如果我们选择不把起泡酒表示为单独的类，那么某款酒是否为起泡酒可以用一个 Boolean 槽的取值来表示：
  若取值为 "true"（"yes"），该酒为起泡酒；若取值为 "false"（"no"），该酒不是起泡酒。
- **Enumerated**（枚举）槽规定该槽的一组特定允许取值。
  例如，我们可以规定 `flavor` 槽只能取三个可能值之一：`strong`（浓郁）、`moderate`（适中）、`delicate`（细腻）。
  在 Protégé-2000 中，枚举槽的类型为 Symbol。
- **Instance** 类型的槽允许定义个体之间的关系。取值类型为 Instance 的槽还必须定义一个允许类的列表，其取值来自这些类的实例。
  例如，`Winery` 类的 `produces` 槽可以以 `Wine` 类的实例作为其取值。[3](#note-3)

<div style="border-left:3px solid #d0d7de;padding:2px 0 2px 12px;color:#888;">
<a id="note-3"></a><b>[3]</b> 有些系统直接用一个类来指定取值类型，而不要求专门声明 Instance 类型的槽。
</div><br/>

图 4 展示了 `Winery` 类中 `produces` 槽的定义。

<img src="img/ontology101-figure-4.png" width="55%" alt=""/><br/>
**图 4.** 槽 `produces` 的定义，用于描述某酒庄生产的葡萄酒。
该槽的基数为多（multiple），取值类型为 Instance，并以 `Wine` 类作为其取值的允许类。

#### 槽的定义域与值域

取值类型为 Instance 的槽，其允许类常被称为该槽的 **值域**（range）。
在图 4 的例子中，`Wine` 类就是 `produces` 槽的值域。
有些系统允许在把槽附着于某个特定类时限制该槽的值域。

被槽附着的类、或槽所描述的属性所属的类，被称为该槽的 **定义域**（domain）。
`Winery` 类是 `produces` 槽的定义域。
在把槽附着于类的系统中，槽所附着的类通常就构成该槽的定义域，无须另行指定定义域。

确定槽的定义域与值域的基本规则是类似的：

> 为槽定义定义域或值域时，应找出能够分别作为该槽定义域或值域的最一般的类或类集。

另一方面，也不要把定义域与值域定义得过于一般：槽定义域中的所有类都应能被该槽所描述，槽值域中所有类的实例都应是该槽的潜在填充值。
也就是说，不应把值域设为 THING（最一般的类），而应选择一个能覆盖全部填充值的类。

不必为 `produces` 槽的值域列出 `Wine` 类的所有可能子类，只需列出 `Wine` 即可。
与此同时，我们也不希望把该槽的值域指定为 THING——本体中最一般的类。

更具体地说：

> 若定义槽值域或定义域的类列表中同时包含某个类及其子类，则应删除该子类。

如果槽的值域同时包含 `Wine` 类与 `Red Wine` 类，我们可以把 `Red Wine` 从值域中去掉，因为它不增加任何新信息：
`Red Wine` 是 `Wine` 的子类，因此该槽值域已经隐含地包含了它以及 `Wine` 类的所有其他子类。

> 若定义槽值域或定义域的类列表包含了类 A 的全部子类、却不含类 A 本身，则值域应只包含类 A，而不包含这些子类。

不必把槽的值域定义为包含 `Red Wine`、`White Wine` 与 `Rosé Wine`（即枚举 `Wine` 的全部直接子类），我们可以把值域限定为 `Wine` 类本身。

> 若定义槽值域或定义域的类列表包含了类 A 除少数几个子类之外的全部子类，则应考虑类 A 是否是更合适的值域定义。

在 "把槽附着于类" 等同于 "把该类加入槽定义域" 的系统中，同样的规则也适用于槽的附着：
一方面，我们应尽量使其一般化；另一方面，又必须确保我们所附着的每个类确实能够具有该槽所表示的属性。
我们可以把 `tannin level` 槽分别附着于每个表示红葡萄酒的类（如 `Bordeaux`、`Merlot`、`Beaujolais` 等）。
然而，既然所有红葡萄酒都具有单宁含量这一属性，我们就应当把该槽附着于更一般的 `Red Wines` 类上。
若把 `tannin level` 槽的定义域进一步一般化（即把它附着于 `Wine` 类），则是不正确的，
因为我们并不用单宁含量来描述白葡萄酒等。

<a id="step-7"></a>

### 步骤 7. 创建实例

最后一步是在层次中创建类的各个个体实例。
定义类的个体实例需要：(1) 选择一个类；(2) 创建该类的一个个体实例；(3) 填写槽取值。
例如，我们可以创建一个个体实例 `Chateau-Morgon-Beaujolais`，表示某款具体的博若莱（Beaujolais）葡萄酒。
`Chateau-Morgon-Beaujolais` 是表示所有博若莱葡萄酒的 `Beaujolais` 类的实例。
该实例定义了如下槽取值（图 5）：

- Body（酒体）：Light（轻盈）
- Color（颜色）：Red（红）
- Flavor（风味）：Delicate（细腻）
- Tannin level（单宁含量）：Low（低）
- Grape（葡萄品种）：Gamay（佳美，`Wine grape` 类的实例）
- Maker（生产者）：Chateau-Morgon（`Winery` 类的实例）
- Region（产区）：Beaujolais（`Wine-Region` 类的实例）
- Sugar（含糖量）：Dry（干型）

<img src="img/ontology101-figure-5.png" width="60%" alt=""/><br/>
**图 5.** `Beaujolais` 类一个实例的定义。
该实例是产自博若莱产区的 Chateau Morgon Beaujolais，由 Chateau Morgon 酒庄以佳美葡萄酿成；
其酒体轻盈、风味细腻、颜色为红、单宁含量低，是一款干型葡萄酒。

<a id="sec-4"></a>

## 4. 定义类与类层次

本节讨论定义类与类层次（[第 3 节](#sec-3)[步骤 4](#step-4)）时需要留意的事项，以及容易犯的错误。
<ins>如前所述，对任何给定领域都不存在唯一的正确类层次。
层次取决于本体的可能用途、应用所需的细节层次、个人偏好，有时还取决于与其他模型兼容的要求。</ins>
不过，我们仍讨论若干在开发类层次时应牢记的准则。
在定义了相当数量的新类之后，退后一步检查正在形成的层次是否符合这些准则是很有帮助的。

<a id="sec-4-1"></a>

### 4.1 确保类层次正确

#### "is-a" 关系

类层次表示一种 "is-a" 关系：如果 B 的每个实例也是 A 的实例，那么类 A 就是 B 的子类。
例如，`Chardonnay`（霞多丽）是 `White wine` 的子类。
理解分类关系的另一种方式是 "kind-of"（一种）关系：霞多丽是一种白葡萄酒；喷气式客机是一种航空器；肉是一种食物。

> 一个类的子类所表示的概念，是超类所表示概念的一种 "kind of"（一种……）。

> **译注**：原文此处的判定条件按字面写作 "若 B 的每个实例也是 A 的实例，则 A 是 B 的子类"，
> 与[步骤 4](#step-4) 中 "若 A 是 B 的超类，则 B 的每个实例也是 A 的实例" 方向相反，应为原文笔误。
> 正确的条件为：**若 A 的每个实例也是 B 的实例，则 A 是 B 的子类**，即 A 是 B 的一种（kind of）。

#### 单款酒不是所有酒的子类

<ins>一种常见的建模错误，是把同一概念的单数形式与复数形式都放进层次，并让前者成为后者的子类。</ins>
例如，定义 `Wines` 类与 `Wine` 类，并让 `Wine` 成为 `Wines` 的子类，是错误的。
一旦把层次理解为表示 "kind-of" 关系，这一建模错误便一目了然：单款 `Wine` 并非一种 `Wines`。
避免此类错误的最佳办法，是在命名类时始终统一使用单数或始终统一使用复数（关于概念命名，见[第 6 节](#sec-6)）。

#### 层次关系的传递性

<ins>子类关系具有传递性：</ins>

> 若 B 是 A 的子类、C 是 B 的子类，则 C 是 A 的子类。

例如，我们可定义 `Wine` 类，然后定义 `White wine` 为 `Wine` 的子类；接着定义 `Chardonnay` 为 `White wine` 的子类。
子类关系的传递性意味着 `Chardonnay` 类同时也是 `Wine` 的子类。
有时我们会区分直接子类与间接子类。**直接子类** 是某类 "最近的" 子类：在层次中，类与其直接子类之间没有其他类。
也就是说，在层次中，类与其直接超类之间没有其他类。
在我们的例子中，`Chardonnay` 是 `White wine` 的直接子类，而不是 `Wine` 的直接子类。

#### 类层次的演化

<ins>随着领域演化，维护一致的类层次可能变得具有挑战性。</ins>
例如，许多年来，所有仙粉黛（Zinfandel）葡萄酒都是红的。
因此，我们把仙粉黛葡萄酒这个类定义为 `Red wine` 类的子类。
然而，后来有些酿酒师开始压榨葡萄，并立即去掉其中产生颜色的部分，从而改变成品酒的颜色。
于是我们得到了颜色为桃红的 "white zinfandel"（白仙粉黛）。
现在我们需要把 `Zinfandel` 类拆分为两个仙粉黛类——`White zinfandel` 与 `Red zinfandel`——并分别把它们归类为 `Rosé wine` 与 `Red wine` 的子类。

#### 类与其名称

区分类与其名称很重要：

> 类表示领域中的概念，而不是指称这些概念的词。

如果我们选用不同的术语，类的名称可以改变，但术语本身所表示的是世界中的客观现实。
例如，我们可能创建 `Shrimps` 类，随后把它改名为 `Prawns`——该类仍表示同一个概念。
凡是曾指向虾类菜肴的恰当葡萄酒搭配，都应改为指向对虾类菜肴。
在实际操作中，应始终遵循以下规则：

> 同一概念的同义词不表示不同的类。

<ins>同义词只是某一概念或术语的不同名称。</ins>
因此，我们不应同时拥有名为 `Shrimp` 的类、名为 `Prawn` 的类，
甚至可能还有名为 `Crevette` 的类；而应当只有一个类，命名为 `Shrimp` 或 `Prawn`。
许多系统允许把一组同义词、译文或显示名称与类关联起来。
若系统不允许这种关联，同义词总可以列入类的文档说明中。

#### 避免类循环

<ins>我们应避免类层次中出现 **循环**（cycles）。</ins>
当某个类 A 有子类 B，同时 B 又是 A 的超类时，我们就说该层次中存在循环。
在层次中制造这样的循环，相当于宣布类 A 与 B 等价：A 的所有实例都是 B 的实例，B 的所有实例也都是 A 的实例。
的确，既然 B 是 A 的子类，B 的所有实例都必须是类 A 的实例；既然 A 是 B 的子类，A 的所有实例也都必须是类 B 的实例。

<a id="sec-4-2"></a>

### 4.2 分析类层次中的兄弟类

#### 类层次中的兄弟类

层次中的**兄弟类**（siblings）是同一个类的直接子类（见 [4.1 节](#sec-4-1)）。

> 层次中的所有兄弟类（根节点除外）必须处于同一一般性层次。

例如，`White wine` 与 `Chardonnay` 不应是同一个类（比如 `Wine`）的子类：
`White wine` 是比 `Chardonnay` 更一般的概念。
兄弟类所表示的概念应在同一条 "线" 上——正如一本书中同一层次的各章节处于同一一般性层次。
从这个意义上说，对类层次的要求类似于对书籍大纲的要求。

不过，层次根部的概念（它们通常表示为某个非常一般的类（如 Thing）的直接子类）代表领域的主要划分，不必是彼此相似的概念。

#### 多少算太多，多少算太少？

对于某个类应有多少个直接子类，并没有硬性规定。
<ins>不过，许多结构良好的本体有 2 到十几个直接子类。因此有如下两条准则：</ins>

> 如果一个类只有一个直接子类，那么可能存在建模问题，或本体尚不完整。
> <br/><br/>
> 如果某个类的子类超过十几个，那么可能需要增设中间类别。

这两条规则中的第一条类似于一条排版规则：项目符号列表不应只有一个条目。
例如，多数勃艮第（Burgundy）红葡萄酒都是金丘（Côtes d'Or）葡萄酒。
假设我们只想表示这一占多数的勃艮第葡萄酒类型，我们可以创建 `Red Burgundy` 类，再创建一个唯一的子类 `Cotes d'Or`（图 6a）。
然而，如果在我们的表示中勃艮第红葡萄酒与金丘葡萄酒本质上是等价的（所有勃艮第红葡萄酒都是金丘葡萄酒，所有金丘葡萄酒也都是勃艮第红葡萄酒），
那么创建 `Cotes d'Or` 类就没有必要，也不为表示增加任何新信息。
如果我们还要纳入夏隆内丘（Côte Chalonnaise）葡萄酒——即产自金丘以南地区、价格更低的勃艮第葡萄酒——
那么我们就会为 `Burgundy` 类创建两个子类：`Cotes d'Or` 与 `Cotes Chalonnaise`（图 6b）。

<img src="img/ontology101-figure-6.png" width="60%" alt=""/><br/>
**图 6.** `Red Burgundy` 类的子类。一个类只有唯一的子类，通常提示建模存在问题。

> **译注**：原文正文以 "Figure 6a"、"Figure 6b"、"Figure 7a"、"Figure 7b" 指代分图，
> 但两幅原图均为左右两栏对比图，图内与图题都未标注 a/b。按正文描述比对图面：
> 图 6 左栏为 6a（`Red Burgundy` 只有唯一子类）、右栏为 6b（增设 `Cotes Chalonnaise` 后有两个子类）；
> 图 7 则相反——右栏为 7a（`Wine` 下直接子类过多的平铺清单）、左栏为 7b（设置中间类别的多层结构）。

现在假设我们把所有类型的葡萄酒都列为 `Wine` 类的直接子类。
这份清单将既包含像 `Beaujolais` 与 `Bordeaux` 这样较一般的葡萄酒类型，也包含像 `Paulliac` 与 `Margaux` 这样较具体的类型（图 7a）。
`Wine` 类拥有的直接子类过多；而若要使本体以更有组织的方式反映不同类型的葡萄酒，
`Medoc` 应是 `Bordeaux` 的子类，`Cotes d'Or` 应是 `Burgundy` 的子类。
同时，设置 `Red wine`、`White wine` 这样的中间类别，也能反映许多人心目中关于葡萄酒领域的概念模型（图 7b）。

不过，如果在这串很长的兄弟类中不存在可用于归组的自然类别，那就没有必要创建人为的类——让这些类保持原样即可。
毕竟，本体是对现实世界的反映；如果现实世界中不存在某种分类，本体也应如实反映这一点。

<img src="img/ontology101-figure-7.png" width="60%" alt=""/><br/>
**图 7.** 对葡萄酒进行分类。把所有葡萄酒与葡萄酒类型直接并列，与设置若干层分类的对比。

<a id="sec-4-3"></a>

### 4.3 多重继承

<ins>多数知识表示系统允许类层次中的多重继承（multiple inheritance）：一个类可以是多个类的子类。</ins>
假设我们想为甜酒（dessert wines）创建一个单独的类 `Dessert wine`。
波特酒（Port wine）既是红葡萄酒又是甜酒。[4](#note-4)
因此，我们定义 `Port` 类具有两个超类：`Red wine` 与 `Dessert wine`。
`Port` 类的所有实例都将同时是 `Red wine` 类与 `Dessert wine` 类的实例。
`Port` 类将从其两个父类继承槽及其 facets。
于是，它将从 `Dessert wine` 类继承 `Sugar` 槽的取值 SWEET，并从 `Red wine` 类继承 `tannin level` 槽以及其 `color` 槽的取值。

<div style="border-left:3px solid #d0d7de;padding:2px 0 2px 12px;color:#888;">
<a id="note-4"></a><b>[4]</b> 我们选择在本体中只表示红波特酒：白波特酒确实存在，但极为罕见。
</div>

<a id="sec-4-4"></a>

### 4.4 何时引入新类（或不引入）

<ins>建模中最难的决策之一，是何时引入一个新类、何时通过不同的属性值来表示某种区分。</ins>
无论是夹杂大量冗余类的深度嵌套层次，还是类过少、把过多信息编码进槽的很扁平的层次，都不易驾驭。
找到恰当的平衡并不容易。

<ins>有几条经验法则有助于判断何时应在层次中引入新类：</ins>

> 类的子类通常 (1) 具有超类所没有的附加属性；或 (2) 具有不同于超类的约束；或 (3) 参与不同于超类的关系。

红葡萄酒可以有不同的单宁含量，而这一属性并不用于描述一般意义上的葡萄酒。
甜酒的 `sugar` 槽取值为 SWEET，而这一点对 `Dessert Wine` 类的超类并不成立。
黑皮诺葡萄酒可能与海产搭配良好，而其他红葡萄酒则不然。
换言之，通常只有当关于某个类有某些可以说、而对超类不能说的内容时，我们才在层次中引入新类。

<ins>从实践角度看，每个子类要么应被添加新的槽，要么应定义新的槽取值，要么应为继承而来的槽覆盖某些 facets。</ins>

<ins>不过，有时即使新类不引入任何新属性，创建它们也有好处。</ins>

> 术语层次中的类不必引入新属性。

例如，有些本体包含领域内常用术语的大型参考层次。
又如，电子病历系统底层的本体可能包含各种疾病的分类。
这一分类也许仅此而已——一个术语层次，不带属性（或所有术语具有同一组属性）。
在这种情况下，把术语组织为层次而非扁平列表仍然有用，因为这样做 (1) 便于浏览与导航；
(2) 使医生能够容易地选择适合当前情形的术语一般性层次。

<ins>引入不带新属性的新类，还有另一个理由：对某些概念加以建模，
而领域专家通常会对这些概念做出区分——即便我们可能已决定不对这一区分本身建模。</ins>
由于我们使用本体来促进领域专家之间、以及领域专家与知识系统之间的沟通，我们希望在本体中反映专家对领域的看法。

<ins>最后，我们不应为每一条附加约束都创建一个子类。</ins>
例如，我们引入了 `Red wine`、`White wine` 与 `Rosé wine` 三个类，因为在葡萄酒世界中这是一种自然的区分；
我们并没有为 "细腻型葡萄酒" "适中型葡萄酒" 等引入类。
定义类层次时，我们的目标是在 "创建有利于类组织的新类" 与 "创建过多类" 之间取得平衡。

<a id="sec-4-5"></a>

### 4.5 新类还是属性值？

<ins>建模领域时，我们常需决定把某种特定区分（如白、红或桃红葡萄酒）建模为属性值，还是建模为一组类。
答案同样取决于我们为本体定义的领域范围与手头的任务。</ins>

我们该创建 `White wine` 类，还是只创建 `Wine` 类并为 `color` 槽填入不同取值？
答案通常在于我们为本体定义的范围：`White wine` 这一概念在我们的领域中多重要？
如果葡萄酒在该领域中只居次要地位，且某款酒是否为白葡萄酒，对其与其他对象的关系并无特别影响，那么我们就不应为白葡萄酒引入单独的类。
对于供生产酒标的工厂使用的领域模型而言，任何颜色的酒标的规则都相同，这一区分并不很重要。
反之，若用于表示葡萄酒、食物及其恰当搭配，红葡萄酒与白葡萄酒则大不相同：它们搭配不同的食物、具有不同的属性，等等。
同样，对于可能用于确定品酒顺序的葡萄酒知识库，葡萄酒的颜色也很重要。因此，我们为 `White wine` 创建单独的类。

> 如果具有不同槽取值的概念会成为其他类中不同槽的约束，那么我们应为该区分创建新类；否则，我们用槽值来表示该区分。

类似地，我们的葡萄酒本体设有 `Red Merlot` 与 `White Merlot` 两个类，而不是为所有梅洛（Merlot）葡萄酒设一个类：
红梅洛与白梅洛确实是不同的酒（由同一葡萄品种酿成），若我们要开发详细的葡萄酒本体，这一区分便很重要。

> 如果某种区分在领域中很重要，且我们认为在该区分上取值不同的对象属于不同种类的对象，那么我们应为该区分创建新类。

考虑某个类的潜在个体实例，也有助于判断是否应引入新类。

> 个体实例所属的类不应频繁变化。

<ins>通常，当我们用概念的外在属性（而非内在属性）来区分类时，这些类的实例将不得不经常从一个类迁移到另一个类。</ins>
例如，在描述餐厅中酒瓶的本体中，不应把 `Chilled wine`（冰镇葡萄酒）作为类。
`chilled` 属性只应作为瓶中葡萄酒的一个特征，因为 `Chilled wine` 的一个实例很容易不再属于该类，随后又重新成为该类的实例。

通常，数字、颜色、位置都是槽值，不会引起新类的创建。
不过葡萄酒是一个显著的例外，因为葡萄酒的颜色对葡萄酒的描述至关重要。

再看另一个例子：人体解剖学本体。在表示肋骨时，我们是为 "第 1 左肋" "第 2 左肋" 等各创建一个类？
还是设一个 `Rib` 类，带有表示序号与侧位（左右）的槽？[5](#note-5)
如果我们想在本体中表示的每根肋骨的信息有显著差异，那么我们确实应为每根肋骨创建一个类。
也就是说，如果我们想表示相邻关系与位置信息（每根肋骨各不相同）以及每根肋骨所发挥的特定功能及其所保护的器官，我们就需要这些类。
如果我们以略低的一般性层次来建模解剖学，且就潜在应用而言所有肋骨都非常相似
（我们只谈论 X 光片上哪根肋骨骨折，而不涉及身体其他部位的含义），那么我们可能想简化层次，只设 `Rib` 类，带两个槽：`lateral position`（侧位）与 `order`（序号）。

<div style="border-left:3px solid #d0d7de;padding:2px 0 2px 12px;color:#888;">
<a id="note-5"></a><b>[5]</b> 这里我们假定每个解剖器官都是一个类，因为我们还想谈论 "约翰的第 1 左肋"。
在世个体的具体器官将在我们的本体中表示个体。
</div>

<a id="sec-4-6"></a>

### 4.6 实例还是类？

判断某个特定概念是本体中的类还是个体实例，取决于本体的潜在应用。
判断类在哪里结束、个体实例从哪里开始，首先要确定表示中最细的粒度层次。
而粒度层次又由本体的潜在应用所决定。换言之，知识库将要表示的最具体的项是什么？
回到我们在[第 3 节](#sec-3)[步骤 1](#step-1) 中识别的能力问题，构成这些问题的答案的最具体概念，正是知识库中个体（individuals）的极佳候选。

> 个体实例是知识库中所表示的最具体的概念。

例如，如果我们只打算谈论葡萄酒与食物的搭配，我们对具体的瓶装酒并不感兴趣。
因此，像 `Sterling Vineyards Merlot` 这样的术语，很可能是我们使用的最具体的术语；于是 `Sterling Vineyards Merlot` 将是知识库中的一个实例。

另一方面，如果除良好的葡萄酒—食物搭配知识库之外，我们还希望维护餐厅的葡萄酒库存清单，那么每瓶葡萄酒都可能成为我们知识库中的个体实例。

类似地，如果我们想为 `Sterling Vineyards Merlot` 的每个具体年份记录不同的属性，
那么该酒的具体年份就是知识库中的实例，而 `Sterling Vineyards Merlot` 则是包含其所有年份实例的类。

还有一条规则可以把某些个体实例 "提升" 为类：

> 如果概念构成自然的层次，我们应把它们表示为类。

考虑葡萄酒产区。起初，我们可能把主要葡萄酒产区（如法国、美国、德国等）定义为类，而把这些大区域中的具体葡萄酒产区定义为实例。
例如，勃艮第（Bourgogne）产区是 `French region` 类的实例。
然而，我们还想说金丘（Cotes d'Or）产区是一个勃艮第产区。
因此，勃艮第产区必须是一个类（为了拥有子类或实例）。
但是，把勃艮第产区作为类、把金丘产区作为勃艮第产区的实例，就显得有些随意：很难清楚地区分哪些产区是类、哪些是实例。
因此，我们把所有葡萄酒产区都定义为类。
Protégé-2000 允许用户把某些类指定为 Abstract，表示该类不能有任何直接实例。
在我们的情形中，所有产区类都是抽象的（图 8）。

<img src="img/ontology101-figure-8.png" width="35%" alt=""/><br/>
**图 8.** 葡萄酒产区的层次。类名旁的 "A" 图标表示该类是抽象的，不能有直接实例。

如果我们从类名中去掉 "region" 一词，同样的类层次就会出错。
我们不能说 `Alsace` 类是 `France` 类的子类：阿尔萨斯并非一种法国；但阿尔萨斯产区确是法国产区的一种。

只有类才能被安排为层次——知识表示系统没有 "子实例"（sub-instance）的概念。
因此，如果术语之间存在自然的层次（如 [4.2 节](#sec-4-2)中的术语层次），我们应把这些术语定义为类，即便它们可能没有自己的任何实例。

<a id="sec-4-7"></a>

### 4.7 限定范围

作为定义类层次的最后一点说明，以下一组规则在判断本体定义何时完成时总是很有帮助：

> 本体不应包含关于该领域的全部可能信息：特化（或泛化）超出应用所需并无必要——上下各至多富余一层即可。

对我们的葡萄酒与食物示例而言，我们无须知道酒标使用什么纸张，也无须知道如何烹制虾类菜肴。

同样，本体也不应包含层次中各类的全部可能属性与区分。

在我们的本体中，我们当然不会包含葡萄酒或食物可能具有的全部属性，我们只表示了本体中各类目最显著的属性。
尽管葡萄酒书籍会告诉我们葡萄的大小，我们并未纳入这一知识。
同样，我们也没有加入人们能想到的所有术语之间的全部关系。
例如，我们并未仅仅为了更完整地表示所定义术语之间的所有相互联系，而在本体中加入 `favorite wine`、`favorite food` 之类的关系。

最后这条规则同样适用于我们已纳入本体的概念之间关系的建立。
考虑一个描述生物学实验的本体：该本体很可能包含生物体（`Biological organisms`）这一概念，
也会包含执行实验的实验者（`Experimenter`）这一概念（带有其姓名、所属机构等）。
诚然，实验者作为一个人，恰好也是生物体。
然而，我们很可能不应把这一区分纳入本体：就这一表示的目的而言，实验者不是生物体，而且我们很可能永远不会对实验者本人做实验。
如果我们要表示关于本体中各类的全部可说之事，`Experimenter` 就会成为 `Biological Organism` 的子类。
然而，就可预见的应用而言，我们无须纳入这一知识。
事实上，为既有类纳入这类附加分类反而有害：现在 `Experimenter` 的实例将具有体重、年龄、物种以及其他有关生物体的数据槽，
而这些在描述实验的语境中完全不相关。
不过，我们应把这样的设计决策记录在本体的文档中，以便那些将查看该本体、却可能并不了解我们所设想应用的用户受益。

<a id="sec-4-8"></a>

### 4.8 不相交的子类

许多系统允许我们显式声明若干类互不相交（disjoint）。
如果若干类不可能有共同的实例，则它们是互不相交的。
例如，我们本体中的 `Dessert wine` 与 `White wine` 两个类并不互不相交：有许多葡萄酒同时是这两个类的实例，
`Sweet Riesling` 类的实例 Rothermel Trochenbierenauslese Riesling 便是其中一例。
与此同时，`Red wine` 与 `White wine` 两个类是互不相交的：没有哪款酒能同时既是红葡萄酒又是白葡萄酒。
声明类互不相交，可使系统更好地校验本体。
如果我们声明 `Red wine` 与 `White wine` 互不相交，随后又创建一个同时是 `Riesling`（`White wine` 的子类）与 `Port`（`Red wine` 的子类）之子类的类，
系统便能指出存在建模错误。

<a id="sec-5"></a>

## 5. 定义属性——更多细节

本节讨论在本体中定义槽（[第 3 节](#sec-3)[步骤 5](#step-5) 与[步骤 6](#step-6)）时需牢记的若干细节，主要是逆槽（inverse slots）与槽的默认值（default values）。

> 译注：OWL 本身不支持属性默认值。这是由其底层的开放世界假设（OWA） 和单调推理特性决定的，并非遗漏。

<a id="sec-5-1"></a>

### 5.1 逆槽

一个槽的取值可能依赖于另一个槽的取值。
例如，若某款 `wine` 由某家 `winery` 生产，那么该 `winery` 也生产那款 `wine`。
这两个关系——`maker` 与 `produces`——被称为 **逆关系**（inverse relations）。
沿 "两个方向" 存储信息是冗余的。
当我们知道某款酒由某酒庄生产时，使用该知识库的应用总能推断出逆关系——该酒庄生产该款酒——的取值。
然而，从知识获取的角度看，使两部分信息都显式可得是方便的。
这种做法允许用户在一处填写葡萄酒、在另一处填写酒庄，知识获取系统随后可自动填写逆关系的取值，从而保证知识库的一致性。

我们的示例中有一对逆槽：`Wine` 类的 `maker` 槽与 `Winery` 类的 `produces` 槽。
当用户创建 `Wine` 类的实例并填写 `maker` 槽的取值时，系统会自动把新创建的实例加入相应 `Winery` 实例的 `produces` 槽。
例如，当我们说 Sterling Merlot 由 Sterling Vineyard 酒庄生产时，系统会自动把 Sterling Merlot 加入 Sterling Vineyard 酒庄所生产葡萄酒的列表中（图 9）。

<img src="img/ontology101-figure-9.png" width="60%" alt=""/><br/>
**图 9.** 带逆槽的实例。`Winery` 类的 `produces` 槽是 `Wine` 类 `maker` 槽的逆槽。填写其中一个槽会触发另一个槽的自动更新。

<a id="sec-5-2"></a>

### 5.2 默认值

许多基于框架的系统允许为槽指定默认值。
如果某个槽取值对某类的大多数实例都相同，我们可以把该值定义为该槽的 **默认值**。
此后，每当创建含有该槽的类的新实例时，系统便自动填入默认值。我们之后可把该值改为 facets 允许的任何其他值。
也就是说，默认值只是为了方便：它们不对模型施加任何新约束，也不以任何方式改变模型。

例如，如果我们即将讨论的大多数葡萄酒都是酒体饱满的，我们可以把 "full" 设为葡萄酒 `body` 的默认值。
于是，除非另有说明，我们所定义的所有葡萄酒都将是酒体饱满的。

注意，这与 **槽值**（slot values）不同：槽值不能被更改。
例如，我们可以规定 `Dessert wine` 类的 `sugar` 槽取值为 SWEET。
那么 `Dessert wine` 类的所有子类与实例的 `sugar` 槽都将是 SWEET 取值，且该值在该类的任何子类或实例中都不能更改。

<a id="sec-6"></a>

## 6. 名称中有什么？

<ins>为本体中的概念定义命名规范并严格遵循这些规范，不仅使本体更易理解，也有助于避免一些常见的建模错误。</ins>
命名概念有许多可选方案，选择其中哪种往往并无特别的理由。不过，我们需要：

> 为类与槽定义命名规范，并遵循它。

知识表示系统的以下特性会影响命名规范的选择：

- 系统是否为类、槽与实例使用同一命名空间？也就是说，系统是否允许有一个与槽同名的类（如类 `winery` 与槽 `winery`）？
- 系统是否区分大小写？也就是说，系统是否把仅大小写不同的名称视为不同名称（如 `Winery` 与 `winery`）？
- 系统在名称中允许哪些分隔符？也就是说，名称中是否可以包含空格、逗号、星号等？

例如，Protégé-2000 为其所有框架（frames）维护单一命名空间，且区分大小写。
因此，我们不能既有类 `winery` 又有槽 `winery`；但我们可以有类 `Winery`（非全大写）与槽 `winery`。
相比之下，CLASSIC 不区分大小写，且为类、槽与个体维护不同的命名空间。
因此，从系统角度看，把类与槽都命名为 `Winery` 并无问题。

<a id="sec-6-1"></a>

### 6.1 大小写与分隔符

<ins>首先，如果我们对概念名采用一致的大小写风格，就能大幅提升本体的可读性。</ins>
例如，常见的做法是把类名首字母大写，而槽名使用小写（假定系统区分大小写）。

当一个概念名包含多个词（如 `Meal course`）时，我们需要分隔这些词。以下是一些可选方案：

- 使用空格：`Meal course`（包括 Protégé 在内的许多系统允许概念名中包含空格）。
- 把词连写并将每个新词首字母大写：`MealCourse`。
- 在名称中使用下划线、连字符或其他分隔符：`Meal_Course`、`Meal_course`、`Meal-Course`、`Meal-course`
  （若使用分隔符，你还需决定每个新词是否首字母大写）。

如果知识表示系统允许名称中包含空格，那么对许多本体开发者而言，使用空格可能是最直观的解决方案。
不过，重要的是考虑你的系统可能与之交互的其他系统。
如果那些系统不使用空格，或你的呈现媒介不能很好地处理空格，那么使用另一种方法可能是有益的。

<a id="sec-6-2"></a>

### 6.2 单数还是复数

类名表示对象的集合。例如，`Wine` 类实际上表示所有葡萄酒。
因此，对一些设计者而言，把该类命名为 `Wines` 而非 `Wine` 可能更自然。
<ins>两种选择没有优劣之分（尽管在实践中类名更常用单数）。
但无论作何选择，都应在本体通篇保持一致。</ins>
有些系统甚至要求用户事先声明概念名将使用单数还是复数，并不允许偏离该选择。

始终使用同一形式，也能防止设计者犯下这样的建模错误：创建 `Wines` 类，随后又创建 `Wine` 类作为其子类（见 [4.1 节](#sec-4-1)）。

<a id="sec-6-3"></a>

### 6.3 前缀与后缀约定

<ins>一些知识库方法学建议在名称中使用前缀与后缀约定，以区分类与槽。</ins>
两种常见做法是给槽名加上前缀 `has-` 或后缀 `-of`。
于是，若选用 `has-` 约定，我们的槽就变成 `has-maker` 与 `has-winery`；
若选用 `-of` 约定，槽则变成 `maker-of` 与 `winery-of`。
这种方法使任何看到某个术语的人都能立即判断它是类还是槽，不过术语名称会略微变长。

<a id="sec-6-4"></a>

### 6.4 其他命名考虑

定义命名规范时还有以下几点值得考虑：

- 不要在概念名中加入 "class" "property" "slot" 之类的字样。
  从上下文看，概念究竟是类还是槽通常总是清楚的。
  此外，若你对类与槽使用不同的命名约定（例如前者首字母大写、后者不用），名称本身就能表明概念是什么。
- 通常应避免在概念名中使用缩写（即使用 `Cabernet Sauvignon` 而非 `Cab`）。
- 某个类的直接子类的名称应全部包含、或全部不包含超类的名称。
  例如，若我们为 `Wine` 类创建两个子类来表示红、白葡萄酒，两个子类名应同为 `Red Wine` 与 `White Wine`，或同为 `Red` 与 `White`，
  而不应一个是 `Red Wine`、另一个是 `White`。

<a id="sec-7"></a>

## 7. 其他资源

我们的示例使用 Protégé-2000 作为本体开发环境。
Duineveld 及其同事（Duineveld 等 2000）描述并比较了若干其他本体开发环境。

我们试图只涉及本体开发的最基础内容，未讨论本体开发的许多高级主题或其他方法学。
Gómez-Pérez（Gómez-Pérez 1998）与 Uschold（Uschold 与 Gruninger 1996）介绍了其他本体开发方法学。
Ontolingua 教程（Farquhar 1997）讨论了知识建模的一些形式化方面。

目前，研究者不仅强调本体开发，也强调本体分析。
随着越来越多的本体被生成与复用，将有更多用于分析本体的工具可用。
例如，Chimaera（McGuinness 等 2000）提供了分析本体的诊断工具。
Chimaera 所执行的分析既包括对本体逻辑正确性的检查，也包括对常见本体设计错误的诊断。
本体设计者可能希望对演进中的本体运行 Chimaera 诊断，以判断其是否符合常见的本体建模实践。

<a id="sec-8"></a>

## 8. 结论

在本指南中，我们描述了面向声明式基于框架系统的本体开发方法学。
我们列出了本体开发过程的各个步骤，并讨论了定义类层次、以及定义类与实例属性等复杂问题。
然而，在遵循了所有规则与建议之后，最需要牢记的一点是：**对任何领域都不存在唯一的正确本体。**
本体设计是一个创造性的过程，不同人设计的两个本体不会完全相同。
本体的潜在应用，以及设计者对领域的理解与看法，无疑会影响本体设计选择。
"布丁好不好，吃了才知道"（The proof is in the pudding）——我们只有在我们为其设计本体的应用中实际使用本体，才能评估其质量。

## 致谢

Protégé-2000（[protege.stanford.edu](http://protege.stanford.edu)）由斯坦福医学信息学 Mark Musen 的研究组开发。
我们使用 Protégé-2000 的 OntoViz 插件生成了部分插图。
我们从 Ontolingua 本体库（[www.ksl.stanford.edu/software/ontolingua](http://www.ksl.stanford.edu/software/ontolingua/)）导入了葡萄酒本体的初始版本，
该库所使用的版本由 Brachman 及其同事发表（Brachman 等 1991），并随 CLASSIC 知识表示系统分发。
随后我们修改了该本体，以呈现面向声明式基于框架本体的概念建模原则。
Ray Fergerson 与 Mor Peleg 对早期草稿的详尽评论极大地改进了本文。

## 术语对照表

| 英文术语 | 中文 | 说明 |
| --- | --- | --- |
| class (concept) | 类（概念） | 描述领域中概念的本体构件，可组织为层次 |
| subclass / superclass | 子类 / 超类 | 分类关系中的下位 / 上位类 |
| instance | 实例（个体实例） | 属于某类的具体对象；知识库中最具体的概念 |
| slot | 槽（属性） | 描述类与实例属性的构件，亦称 role 或 property |
| facet | 约束（facet） | 描述槽取值类型、允许取值、基数等特征 |
| cardinality | 基数 | 槽可取值个数，分单基数与多基数，可设最小/最大值 |
| domain / range | 定义域 / 值域 | 槽所描述的类 / 槽取值的允许类 |
| inverse slot | 逆槽 | 两个相互可推断的槽（如 maker 与 produces） |
| default value | 默认值 | 为方便填写而设的槽初值，可被更改，不施加约束 |
| disjoint classes | 互不相交的类 | 不能有共同实例的若干类 |
| multiple inheritance | 多重继承 | 一个类同时是多个类的子类 |
| competency questions | 能力问题 | 用于确定与校验本体范围的问题清单 |
| knowledge base | 知识库 | 本体与一组个体实例的集合 |
| frame-based system | 基于框架的系统 | 以框架（frame）声明式描述类与槽的系统 |
| "is-a" / "kind-of" relation | "is-a" / "kind-of" 关系 | 类层次所表示的从属与 "一种" 关系 |

## 参考文献

<!-- markdownlint-disable MD013 MD029 MD033 -->

> 译注：按约定，参考文献保留英文原貌（未作翻译），格式与编号与原文一致（按作者姓氏字母顺序排列）。

Booch, G., Rumbaugh, J. and Jacobson, I. (1997). The Unified Modeling Language user guide.
Addison-Wesley.

Brachman, R.J., McGuinness, D.L., Patel-Schneider, P.F., Resnick, L.A. and Borgida, A. (1991).
Living with CLASSIC: When and how to use KL-ONE-like language.
In: *Principles of Semantic Networks*, J. F. Sowa (ed.), Morgan Kaufmann: 401–456.

Brickley, D. and Guha, R.V. (1999). Resource Description Framework (RDF) Schema Specification.
Proposed Recommendation, World Wide Web Consortium: [http://www.w3.org/TR/PR-rdf-schema](http://www.w3.org/TR/PR-rdf-schema).

Chimaera (2000). Chimaera Ontology Environment.
[http://www.ksl.stanford.edu/software/chimaera](http://www.ksl.stanford.edu/software/chimaera).

Duineveld, A.J., Stoter, R., Weiden, M.R., Kenepa, B. and Benjamins, V.R. (2000).
WonderTools? A comparative study of ontological engineering tools.
*International Journal of Human-Computer Studies* 52(6): 1111–1133.

Farquhar, A. (1997). Ontolingua tutorial.
[http://ksl-web.stanford.edu/people/axf/tutorial.pdf](http://ksl-web.stanford.edu/people/axf/tutorial.pdf).

Gómez-Pérez, A. (1998). Knowledge sharing and reuse.
In: *Handbook of Applied Expert Systems*, Liebowitz (ed.), CRC Press.

Gruber, T.R. (1993). A Translation Approach to Portable Ontology Specification.
*Knowledge Acquisition* 5: 199–220.

Gruninger, M. and Fox, M.S. (1995). Methodology for the Design and Evaluation of Ontologies.
In: *Proceedings of the Workshop on Basic Ontological Issues in Knowledge Sharing*, IJCAI-95, Montreal.

Hendler, J. and McGuinness, D.L. (2000). The DARPA Agent Markup Language.
*IEEE Intelligent Systems* 16(6): 67–73.

Humphreys, B.L. and Lindberg, D.A.B. (1993). The UMLS project: making the conceptual connection
between users and the information they need.
*Bulletin of the Medical Library Association* 81(2): 170.

McGuinness, D.L., Abrahams, M.K., Resnick, L.A., Patel-Schneider, P.F., Thomason, R.H.,
Cavalli-Sforza, V. and Conati, C. (1994). Classic Knowledge Representation System Tutorial.
[http://www.bell-labs.com/project/classic/papers/ClassTut/ClassTut.html](http://www.bell-labs.com/project/classic/papers/ClassTut/ClassTut.html).

McGuinness, D.L., Fikes, R., Rice, J. and Wilder, S. (2000). An Environment for Merging and
Testing Large Ontologies.
In: *Principles of Knowledge Representation and Reasoning: Proceedings of the Seventh International
Conference (KR2000)*, A. G. Cohn, F. Giunchiglia and B. Selman (eds.), San Francisco, CA,
Morgan Kaufmann Publishers.

McGuinness, D.L. and Wright, J. (1998). Conceptual Modeling for Configuration: A Description
Logic-based Approach.
*Artificial Intelligence for Engineering Design, Analysis, and Manufacturing* — special issue on Configuration.

Musen, M.A. (1992). Dimensions of knowledge sharing and reuse.
*Computers and Biomedical Research* 25: 435–467.

Ontolingua (1997). Ontolingua System Reference Manual.
[http://www-ksl-svc.stanford.edu:5915/doc/frame-editor/index.html](http://www-ksl-svc.stanford.edu:5915/doc/frame-editor/index.html).

Price, C. and Spackman, K. (2000). SNOMED clinical terms.
*BJHC&IM — British Journal of Healthcare Computing and Information Management* 17(3): 27–31.

Protege (2000). The Protege Project. [http://protege.stanford.edu](http://protege.stanford.edu).

Rosch, E. (1978). Principles of Categorization.
In: *Cognition and Categorization*, R. E. and B. B. Lloyd (eds.),
Hillside, NJ, Lawrence Erlbaum Publishers: 27–48.

Rothenfluh, T.R., Gennari, J.H., Eriksson, H., Puerta, A.R., Tu, S.W. and Musen, M.A. (1996).
Reusable ontologies, knowledge-acquisition tools, and performance systems: PROTÉGÉ-II solutions
to Sisyphus-2. *International Journal of Human-Computer Studies* 44: 303–332.

Rumbaugh, J., Blaha, M., Premerlani, W., Eddy, F. and Lorensen, W. (1991).
*Object-oriented modeling and design*. Englewood Cliffs, New Jersey: Prentice Hall.

Uschold, M. and Gruninger, M. (1996). Ontologies: Principles, Methods and Applications.
*Knowledge Engineering Review* 11(2).
