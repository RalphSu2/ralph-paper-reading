
# Empowering Practical Root Cause Analysis by Large Language Models for Cloud Incidents - 2023

文章定位的核心问题：
At the heart of RCA lies the fundamental challenge of
efficiently collecting and interpreting comprehensive, incident- specific data within a limited time frame. 

Fast Text as embedding model
https://fasttext.cc/


Micro F1 & Macro F1 score
https://www.linkedin.com/pulse/f1-score-yeshwanth-n/
https://iamirmasoud.com/2022/06/19/understanding-micro-macro-and-weighted-averages-for-scikit-learn-metrics-in-multi-class-classification-with-example/

内容很多，理解的不够精粹，只好干巴巴过论文。

看论文带的若干问题：
Goal: 没有目标全自动，而是让oncall engineer可以来build pipeline
SOP/TSG的局限：
- Manual data integration
- Outdated information
- Insufficient detail and coverage

Incident insights:
- determining the root cause based on a single data source can be challenging.
- incidents stemming from similar or identical root causes often recur within a short period.
- incidents with new root causes occur frequently and pose a greater challenge to analyze

<img src="./rcacopilot.png" width="80%"/>

Handler are hardcoded, but resuseable. 

<img src="./rcacopilot-hanlder.png" width="80%" />

结论：
- GPT Summarization提高很大
- Few shot比zero short提高很多
- Diagnostic information混上action output反而效果不好了，信息太多。
  - 这个和前一篇的不太一样？前一篇说如果给定root cause，对给mitigation plan提高还是很好的(10%-30%)
- 