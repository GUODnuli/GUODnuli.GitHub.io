---
title: "注意力与自注意机制模型"
description: "深入解析注意力机制与 Self-Attention 模型：从 Word Embedding、Q/K/V 矩阵推导到 Softmax 归一化与全局相关性可视化。"
pubDate: "2023-10-28"
category: "深度学习"
tags:
  - "RNN"
  - "大语言模型"
legacyPath: "2023/10/28/注意力与自注意机制模型"
---

## 注意力是什么
![注意力简述](/images/posts/self-attention/fig-01.jpg)
视觉注意力是人类大脑处理视觉信号的处理机制。人类通过快速扫描全局图像，获取需要重点关注的目标区域，也就是注意力焦点，而后再对这一区域投入更多资源，以获取更多所需关注目标的细节信息。
## 模型输入
### 复杂输入
输入为单个向量
![单向量输入](/images/posts/self-attention/fig-02.jpeg)
输入为向量集合
![向量集合](/images/posts/self-attention/fig-03.jpeg)
### 以向量集合作为输入
例句：this is a cat
**One-hot Encoding**
在这个句子中，我们可以将每个单词量化为一个向量，建立一个简单的映射，即One-hot Encoding（独热编码）。在这个编码体系中。
优点：
1. 对于人类来说，可读性高。
缺点：
1. 稀疏矩阵，数据利用率低。
2. 每个单词的向量维度太高（长度太长），几乎无法处理。
```text
One-hot Encoding
apple    = [1 0 0 0 0......]
bag      = [0 1 0 0 0......]
cat      = [0 0 1 0 0......]
dog      = [0 0 0 1 0......]
elephant = [0 0 0 0 1......]
```
**Word Embedding**
Word Embedding（词嵌入）是自然语言处理和机器学习中用于表示词或短语的技术。词嵌入通过将单词或短语映射到向量空间中的实数向量来捕获单词之间的语义关系，这些实数向量的维度通常远小于词汇表的大小。这种转换使得词汇中的单词在计算机中有了稠密的数值表示，从而方便了后续的计算和处理。
Word Embedding的主要特点：
1. 语义关系：相似或相关的词在向量空间中往往距离接近。
2. 维度缩减：将高维的One-hot Encoding转化为较低的维度，通常为几十到几百维。
3. 可以被训练：虽然有预训练的词嵌入模型可供使用，但可以根据特定任务进一步训练它们。
4. 捕获复杂的关系：例如，利用词嵌入，某些算法可以识别"king" - "man" + "woman"接近于"queen"。
Word Embedding可视化
[TensorFlow Document](https://www.tensorflow.org/text/guide/word_embeddings)
[可视化](http://projector.tensorflow.org/)
![Word Embedding](/images/posts/self-attention/fig-04.jpeg)
## 模型输出
- 每个向量对应一个输出
![每个向量对应一个输出](/images/posts/self-attention/fig-05.jpeg)
- 所有向量对应一个输出
![多向量对应一个输出](/images/posts/self-attention/fig-06.jpeg)
- 模型自己决定输出
![模型自己决定输出](/images/posts/self-attention/fig-07.jpeg)
### 序列标注

Sequence labeling（序列标注）是自然语言处理中的一种常见任务，其目标是为序列中的每个元素分配一个标签。这种任务特别适合于那些单词或标记的标签依赖于其上下文（即它在序列中的前后位置）的情境。

常见的序列标注任务包括：

1. **词性标注 (Part-of-Speech Tagging)**：为每个单词分配一个词性标签，如名词、动词、形容词等。
    
    例如:  
    输入: "She loves coding."  
    输出: "She/PRP loves/VBZ coding/VBG ./."  
    
2. **命名实体识别 (Named Entity Recognition, NER)**：识别文本中的命名实体，如人名、地点、组织名等，并为这些实体分配标签。
    
    例如:  
    输入: "Barack Obama was born in Hawaii."  
    输出: "Barack Obama/PERSON was/O born/O in/O Hawaii/LOCATION ./."  
    
3. **分块 (Chunking)**：识别文本中的词组或“块”，如名词短语或动词短语。
    
    例如:  
    输入: "She loves coding."  
    输出: "[She/PRP] [loves/VBZ coding/VBG] ./."  
    
4. **语言模型标注**：为序列中的每个单词预测其后的单词。
![全连接](/images/posts/self-attention/fig-08.jpeg)
## 自注意机制 [Self-attention](https://arxiv.org/pdf/1706.03762.pdf)
### 基础模型
![自注意模型](/images/posts/self-attention/fig-09.jpeg)
### Self-attention层
![Self-attension层连接情况](/images/posts/self-attention/fig-10.jpeg)
**相关性计算**
[**Dot-product**](https://zhuanlan.zhihu.com/p/359975221)
![点乘相关性计算](/images/posts/self-attention/fig-11.jpeg)
**Additive**
![加法相关性计算](/images/posts/self-attention/fig-12.png)
### 归一化注意力权重
通常在归一化注意力权重这一阶段使用Soft-max函数

$a_{1,i}'=\frac {exp(a_{1,i})} {\sum_j exp(a1,i)}$

其中$exp()$为指数化函数，指数化是指将一个数的底数提高到某个指数的操作。在数学中，指数函数是一个非常基础的函数。例如，对于数$a$进行指数化操作为$exp(a)=e^a$
在上述的自注意力机制的公式中，指数化的操作有两个目的：
1. **确保所有的得分都是正的**：无论 $a_{1,i}$的值是正还是负，经过指数函数处理后的结果都是正数。
2. **增大得分之间的差异**：有助于使得原本就较大的得分在指数化后变得更大，而原本较小的得分变得更小，这样有助于在softmax操作中将更多的注意力集中在原本得分较高的部分。
事实上在归一化注意力权重时除了使用softmax函数，还可以使用其他函数
- Sigmoid函数
- Tanh函数
- Gated Softmax
- Sparsemax
- Entmax函数
- Power Mean函数
他们在不同的任务中可能会产生比Softmax更好的效果，因此需要具体情况具体分析使用哪一种归一化注意力权重的方式。当然Softmax还是最常见的归一化方式。
计算归一化注意力权重$a'$
![Self-attention详解1](/images/posts/self-attention/fig-13.jpeg)
计算注意力得分$b'$
![Self-attention详解2](/images/posts/self-attention/fig-14.jpeg)
$b'$即包含$a^1$向量对于当前所有向量$[a^1,a^2,a^3,a^4]$相关性数据的一个新的向量，然后投入到Full-connected层内进行计算。
继续计算$b^2、b^3、b^4$
![Self-attention详解3](/images/posts/self-attention/fig-15.jpeg)
![Self-attention详解4](/images/posts/self-attention/fig-16.jpeg)
![Self-attention详解5](/images/posts/self-attention/fig-17.jpeg)

### $q^i,k^i,v^i$是如何产生的？
$q^i,k^i,v^i$实际上是三个矩阵$Q,K,V$的分量形式，这些分量合并起来就如同下面三幅图的左侧展示的那样，而想要计算获得这三个矩阵，我们需要三个对应的权重矩阵，即$W^q,W^k,W^v$。将他们与我们输入的a组成的矩阵相乘后，即可得到$Q,K,V$，这三个矩阵称为Query，Key，Value，中文译为查询，键，值（命名真的挺抽象的，Google论文里的命名）。
然后在我们训练模型的时候，三个权重矩阵$W^q,W^k,W^v$会随训练结果进行修正，直到训练结束才会定下具体数值，因此我们可以随机初始化这三个权重矩阵以开始我们的训练。
**矩阵乘法**
![矩阵乘法](/images/posts/self-attention/fig-18.jpeg)
$q^i=W^qa^i$
![计算Q矩阵](/images/posts/self-attention/fig-19.jpeg)
$k^i=W^ka^i$
![计算K矩阵](/images/posts/self-attention/fig-20.jpeg)
$v^i=W^va^i$
![计算V矩阵](/images/posts/self-attention/fig-21.jpeg)
$A=QK^T$
如何通过矩阵与向量之间的共性使我们的向量内积与向量外积拓展至矩阵相乘呢？
![计算转化详解1](/images/posts/self-attention/fig-22.jpeg)
![计算转化详解2](/images/posts/self-attention/fig-23.jpeg)
[计算过程](https://matrixcalc.org/zh-CN/#transpose%28%7B%7B2%2e1,2%2e7,1%2e9,1%2e2%7D,%7B0%2e3,-1%2e2,1%2e4,-0%2e1%7D,%7B0%2e1,4%2e8,-0%2e4,4%2e3%7D,%7B0%2e4,5%2e3,2%2e6,3%2e2%7D%7D%29)
![计算demo](/images/posts/self-attention/fig-24.jpeg)
![softmax归一化](/images/posts/self-attention/fig-25.jpeg)
![V&A'矩阵计算](/images/posts/self-attention/fig-26.jpeg)
至此，我们就得到了self-attention这层的输出$O$，它是由四个向量$b^i$组成的一个4x4矩阵（因为我们的输入是4个4维度的单词向量），这个矩阵内已经包含了这些单词之间的全局相关性数据。因此模型获得了关联上下文进行文本生成的能力。
### 全局相关性可视化
![实验数据1](/images/posts/self-attention/fig-27.jpeg)
![实验数据2](/images/posts/self-attention/fig-28.jpeg)
