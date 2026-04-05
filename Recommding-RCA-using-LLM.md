
# Cloud Incidnet的挑战是什么
Paper "Large-language models for automatic cloud incident management" references
 "How to Fight Production Incidents? An Empirical Study on a Large-scale Cloud Service(opens in new tab)" - 这个有个分析
 结论是需要automated rca来减少ttr??

## 值得一读： https://www.youtube.com/watch?v=j6Z-TawfQns

微软teams的级别0-3的故障分布

RCA:

<img src="./Incident-distibution.png" width="50%"/>

40%故障是代码、配置问题, 60%非代码(infra/network/db..)

Mitigation:

<img src="./Mitigation.png" width="50%"/>

40%故障是代码、配置问题, 但是80%的故障解决不是通过代码修复解决的。其中40%是通过回滚和缩扩容，切流量解决问题。

Long TTR分析(delayed response):

TTD:

<img src="./ttd-code-issue.png" width="50%"/>

代码的问题ttd更长，另外改代码太慢了。

<img src="./long-ttd.png" width="50%"/>

52%没有failure， 17%信号缺失或者缺乏覆盖

TTR: MS这里也是一脸迷糊

<img src="./ttr.png" width="50%"/>

30%long ttr因为文档流程，手动操作或过慢部署。

<img src="./automation-opportunity.png" width="50%"/>

<img src="./test-before-prod.png" width="50%"/>

## An Empirical Investigation of Incident Triage for Online Service Systems

讨论了下incidnet triage的时候ticket reassignment(意味着错误的方向给了错误的团队)对ttr的影响，见论文page 4.

<img src="./reassign-1.png" width="50%"/><img src="./reassign-2.png" width="50%"/>
<img src="./reassign-3.png" width="50%"/><img src="./reassign-4.png" width="50%"/>

In this figure, each bar represents the average increment in incident-triage time due to reassignment for the corresponding subject. The increment ranges from 1.09X to 24.32X, and the average increment on all the subjects is up to 10.16X. This result demonstrates that reassignment could incur huge cost, showing the strong demand for accurate incident triage.

然后论文又对bug-triage技术和rca triage技术的共同点进行了分析，六大技术（不甚了解）。结论都不知道怎么写了，直接调到论文给大家解读一下吧，有些图标需要群策群力理解。

最后关于提高Incident triage time的建议，文中给了几个建议：
- Leveraging more incident data
- Leveraging the time and location correlations among incidents
- Considering the workload of teams (cost aware assignment，有点超出我的思路了，大厂不得加人么)

### 传统aiops定位的方案和挑战，以及<llm怎么能帮助到这些挑战>



# 本篇论文 

"Recommending Root-Cause and Mitigation Steps for Cloud Incidents using Large Language Models" 论文对比了不同模型对rca recommendation的效果，gpt3.5有明显优势。这本身不是什么新闻，那他这套对比方式可以学习复用不？比如我们来验证我们自己tune的模型和原生模型的区别，以及我们tune的模型和core ai tune的模型的差别，justify我们自己tune的必要性）。
also : https://www.microsoft.com/en-us/research/blog/large-language-models-for-automatic-cloud-incident-management/ 

论文中看几件数据：
- llm找root cause有多准 (rq1)
- llm给mitigation step的效果 (rq2)
- 有必要fine tune model吗 (rq3)
- 单task单model，还是多task一个模型？(rq4) - train贵吗，丫的大厂真有钱啊
  - multiple task learning解释
- 找对root cause对给mitigation step有多大帮助 (rq5) - 这个还需要验证？但是是个好问题，特别是我们安排triage & remediation工作的时候
- 不同模型是不是对给定类型的incidnet处理的更好(rq6) - 这个也很有意思的问题

微软有detection, triage(类似sec，找到合适的团队找原因解决), diagnostic, mitigation。ticket driven update，这点和ebay有点不同，tdo似乎保持incident更新不是很频繁、及时。来看看论文怎么做的

1. Data Set做了区分
- root cause analysis
- mitigation steps
1. Baseline确定: 其他模型没啥意思，目的看openai gpt3和LoRA finetune的对比
2. Evaluation Metrics
指标介绍: 能理解table中数字的意义
    - Lexical Metrics: 先看生成文字怎么样
BLEU4 https://coladrill.github.io/2018/10/20/%E6%B5%85%E8%B0%88BLEU%E8%AF%84%E5%88%86/
<解释一下bleu4度量的原理和效果>
https://zhuanlan.zhihu.com/p/223048748
METEOR
    - Semantic metrics
      - NUBIA <没看懂>
1. 结果解读 <看论文中的图表和标注>
   
2. 



小结论:
The average gains for GPT-3.5 metrics for different tasks were as follows: 

- For root cause and mitigation recommendation tasks, Davinci-002 (GPT-3.5) provided at least 15.38% and 11.9% gains over all the GPT-3 models, respectively, as shown in Table 1.
- When we generated mitigation plans by adding root cause as input to the model, GPT-3.5 model provided at least an 11.16% gain over the GPT-3 models.
- LLMs performed better on machine reported incidents (MRIs) as opposed to customer reported incidents (CRIs), due to the repetitive nature of the MRIs.
- Fine-tuning LLMs with incident data improved performance significantly. A fine-tuned GPT-3.5 model improved the average lexical similarity score by 45.5% for root cause generation and 131.3% for mitigation generation tasks over zero-shot (i.e., inferencing directly on pretrained GPT-3 or GPT-3.5 model) setting.



论文里还写了一些关于llm on software engineering特别是code gen, test gen。以及若干关于correlation的方式 ref#59 (关于performance degrading的traige，这是目前us peer proposed的场景), ref#60(correlate event with time series).
