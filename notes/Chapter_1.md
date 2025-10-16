# Chapter 1: Categories: the idea - 笔记

## 章节定位

**Cheng的核心主张**：范畴论是"mathematics of mathematics"，但不需要先掌握所有数学才能学习它。她的经验："category theory helped me to understand all those other parts of pure math that I had never really understood before"——顺序是反的。

**本章目标**：呈现范畴论背后的想法和精神（ideas and spirit），作为全书的非正式概览，形式系统将在后续章节渐进展开。

---

## 1.1 Abstraction and analogies

**核心观点**：
- 严格逻辑"only works properly in abstract settings"
- 抽象是"the process of deciding on some details to ignore"以确保逻辑完美运作
- 目标：eliminate ambiguity from arguments（但承认"ambiguity is one of the things that can make human life rich and beautiful"）

**关键洞察**：
- 抽象本身"has the potential to be ambiguous"
- 范畴论提供"a secure framework for performing abstractions"

**引用**："abstraction is the process of deciding on some details to ignore in order to ensure that our logic does work perfectly"

---

## 1.2 Connections and unification

**核心观点**：
- 抽象"takes us further away from 'real' situations"，但同时"enables us to make connections between situations that are further apart"
- 目的：研究所有情况"all at once instead of having to do the work over and over again"

**关键术语**：
- Pattern spotting：模式可以是单一情况内的连接，也可以是不同情况间的连接
- Unification：不是"making everything the same"，而是"making an abstract theory that can encompass and **illuminate** many different things"

**范畴论的特性**：可以"simultaneously encompass a broad range of topics and also a broad range of scales by zooming in and out"

---

## 1.3 Context

**核心原则**：
> "we should always study things in context rather than in isolation"

**类比**："a bit like always setting a frame of reference first"

**关键机制**：
- Context消除歧义的方式："from the start"，不是事后补救
- 事物"can take on very different meanings and different characteristics in different contexts"
- 例子：1+1=2 "provided we are in a context of things behaving like ordinary numbers"

**纪律性**：
- "discipline and driving principle"：总是意识到并明确"what context we're considering"

**生活应用**：
- 从数学到社会正义的跃迁："contextual evaluation"而非"positive discrimination"
- Context影响"how they should be treated, or what opportunities they deserve"

---

## 1.4 Relationships

**核心转变**：
> "what is important in a given context is the ways in which things are related to one another, not their intrinsic characteristics"

**relationship类型定义context**：
- "The types of relationship we consider are often key to determining what context we're in"
- 同样的事物（如数字）可以有不同的relationship类型：
  - 按大小排序（order relationship）
  - 按整除性组织（divisibility relationship）

**flexibility**：
- Relationships"can essentially be anything, as long as they satisfy some basic principles"
- 这些原则"ensuring that they can be organized in a mildly tractable way"

**权衡（trade-off）**：
- 太多约束 → 像"totalitarian state with very strict laws"
- 太少约束 → "chaos and anarchy"
- 范畴论："achieves a productive balance between those"

---

## 1.5 Sameness

**核心问题**：equality是"much too strong a notion of sameness in category theory"

**关键例子**：
- 5+1 = 1+5："we really mean that the outcomes are the same, not that the two sides of the equation are actually completely the same"
- 如果两边完全相同，"there would be no point writing down the equation"

**sameness的谱系**：
- 数字：equality足够
- 人：equality"becomes rather complicated"（机会？尊严？权利？）
- 范畴论的目标："more subtle and complex than direct equality, but still unambiguous enough to be discussed in rigorous logical arguments"

**更好的问题**：
- 不是"whether two things are equal or not"
- 而是"in what ways they are and aren't equal"
- 以及"how much and in what ways do they fail to be equal"

---

## 1.6 Characterizing things by the role they play

**核心立场**：
> "characterize things by the role they play in context rather than by some intrinsic characteristics"

**反本质主义**（但微妙的）：
- "the whole idea of intrinsic characteristics is rather shaky"
- 连数学objects也如此："5 is prime" only in the context of whole numbers，不是在fractions中

**语言的混淆**：
- "pumpkin spice"：按role命名（在南瓜派中的角色）
- "pound cake"：按property命名（重量）

**优势**：
- 能够"make comparisons across different contexts, by finding things that play analogous roles in other contexts"

**universal properties预告**：
- 不是"universal regardless of context"
- 而是"the property of being somehow extreme or canonical within a context"
- "tells us something about the objects...but it can also tell us something about the context itself"

---

## 1.7 Zooming in and out

**核心比喻**：
> "like a theory that unifies the sub-atomic level with the level of galaxies"

**自指的非悖论性**：
- 范畴论是数学的理论，但"itself also a mathematical object"
- 可以"used to study itself"
- 不是循环，而是"we find ourselves in a slightly higher dimension of category theory"

**dimensions的含义**：
- "refer to levels of relationship"
- 1维：relationships between objects
- 2维：relationships between relationships
- 3维：relationships between relationships between relationships
- ∞维：无逻辑停止点

**higher-dimensional category theory**：
- Cheng的研究领域
- "ultimate 'fixed point' of theories"：理论研究自己，仍然是同一理论

**为什么需要higher dimensions**：

> "This is not just about abstraction for the sake of it...It is about **subtlety**"

- "every extra dimension gives us another layer of possible subtlety"
- 目标：平衡"nuance with rigor"

**对抗非黑即白**：
- Discourse"has become black-and-white in futile attempts to be decisive"
- Higher dimensions训练："we don't need to resort to black-and-white, and so that we don't want to either"（注意：不需要也不想）

**数学作为训练场**：
- "spectacular controlled environment"
- 目标：让思维"becomes second nature"
- "even if the theory is not directly applicable in the rest of our lives, the thinking becomes second nature"

---

## 1.8 Framework and techniques

**澄清**：范畴论"might sound like a philosophy more than anything else"，但：
> "It is only guided by these various philosophies. It is still entirely rigorous technical mathematics"

**framework包含**：
- Formal definition of a category as algebraic structure
- Techniques for studying these structures
- Methods for constructing and investigating particular features

**本书的教学立场**：
- 不期望"fluent in all aspects"
- 目标："mainly to be able to read and appreciate it"
- 类比：语言学习有productive（生产性）和receptive（接受性）两个维度，数学教育往往只承认前者

**旅游的重新估值**：
- Tourism不应是贬义词
- "Well-informed and curious tourists are a valuable part of cultural exchange"
- 有些游客"become long-term visitors, permanent residents, or even citizens"

**渐进性**：
- 不是"deposited in a foreign country where nobody speaks your native tongue"
- 而是"something more gentle than that"
- "The next few chapters will build up to the formal language gradually"

---

## 章节总结

**第一章的功能**：
- 非正式概览（informal overview）
- 列举核心思想（ideas and principles）
- 承认"might seem a little vague"但"will become clearer as the book progresses"

**核心哲学链**：
1. Abstraction决定忽略什么
2. 这让我们看到Connections和统一
3. 但必须总是在明确的Context中
4. Context由Relationships定义
5. Relationships需要细微的Sameness概念
6. 通过Role而非intrinsic properties来characterize
7. 可以在不同dimensions间Zoom
8. 所有这些需要严格的Framework来实现
