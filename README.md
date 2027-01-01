# fall-detection-tutorial · 摔倒检测训练全过程教学

[在线体验](https://yfeiwu.github.io/fall-detection-tutorial/) · Live demo on GitHub Pages

面向初学研究生的交互式教学页：以扶梯摔倒检测为选题，完整复现一个分类模型从数据准备、打标签、划分、训练、验证、预测到部署的全过程。实验在 Google Colab 免费 Tesla T4 上完成，验证集 Top-1 **95.67%**。

An interactive tutorial for beginner graduate students: train a fall-detection classifier end to end — data, labeling, split, training, validation, prediction, deployment — on a free Colab Tesla T4. Validation Top-1: **95.67%**.

## 实验结果

| 项 | 值 |
| --- | --- |
| 模型 | YOLO11n-cls（1,528,586 参数，3.2 GFLOPs） |
| 数据 | 4,002 张公开摔倒 / 非摔倒图片（fall 1,274 / normal 2,728），85/15 划分 |
| 训练 | Colab Tesla T4，15 epochs，imgsz 224，batch 64，约 17.6 分钟 |
| 验证集 | Top-1 **95.67%**，Top-5 100%，峰值在 epoch 13 |
| 权重 | `best.pt` 3.1 MB，推理约 0.3–1.1 ms/张 |

## 页面上有什么

- 8 步教学流程，每步配可复制代码
- 15 epoch 训练曲线可播放、可拖动回放
- 指标卡与概念小课堂（Top-1、过拟合、数据划分等）
- 5 道思考题（可展开答案）与复现清单
- 瑞士现代主义学术风（UI/UX Pro Max 设计系统：海军蓝 #1E3A5F / 研究金 #A16207，衬线标题）

## 使用

打开[在线页面](https://yfeiwu.github.io/fall-detection-tutorial/)即可。单文件页面，零外部依赖，也可下载 `index.html` 本地打开。照页面复现清单走一遍即可在 Colab 免费 T4 上重跑全部训练。

## 已知局限

- 当前是**通用摔倒检测基线**，训练数据为公开通用场景，**不是扶梯专用数据**，95.67% 不代表扶梯场景准确率
- 扶梯场景微调需要扶梯视角的图片/视频数据，待补充
- 分类模型只判断单帧，实际报警还需视频时序逻辑

## 文件结构

```text
index.html   单文件教学页（曲线数据与代码全部内嵌）
README.md    本说明
```

## 许可

MIT（页面代码）。训练数据来自 Hugging Face `neljhoel/Datachallenge_CM4606`（CC-BY-4.0）。
