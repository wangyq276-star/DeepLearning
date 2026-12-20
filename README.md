# DeepLearning

《动手学深度学习》（Dive into Deep Learning，李沐）的代码实现与学习笔记，同时包含李宏毅机器学习 2022 春季课程的作业代码。全部基于 PyTorch 完成。

- 《动手学深度学习》在线阅读：https://zh.d2l.ai/
- 李宏毅机器学习 2022 春季课程参考仓库：https://github.com/virginiakm1988/ML2022-Spring

## 目录结构

```text
DeepLearning/
├── Notebook/            # 动手学深度学习的代码实现与笔记(主要的.ipynb文件)
│   ├── data/            # 笔记本中用到的数据集（如 FashionMNIST）
│   ├── book/            # 笔记本中用到的文本数据
│   └── language/        # 机器翻译用到的语料数据
├── HW01_COVID-19/       # 李宏毅机器学习 HW1：COVID-19 阳性率预测
└── Kaggle_contest/      # 一些 Kaggle 练习
    ├── Classify_leaves/ # 树叶分类
    └── House_predict/   # 房价预测
```

## Notebook 内容

按照《动手学深度学习》的章节大致分为以下几部分：

- **基础**：`linear_regression_model`、`softmax_classification_model`、`mutiplayer_perceptron`、`underfit_overfit`、`weight_recess`（权重衰减）、`dropout`、`batch_normal`、`Using_of_Numpy`
- **卷积神经网络**：`convolution_LeNet`、`AlexNet`、`VGG`、`NiN`、`GoogLeNet_inception`、`ResNet`、`DenseNet_conv`、`DenseNet_Linear`
- **循环神经网络**：`sequence`、`text-preprocessing`、`Language_module`、`RNN_deep`、`RNN_bidirection`、`RecurrentNet`、`GRU_unit`、`LSTM_unit`
- **注意力机制**：`attention-cue`、`attention_nadaraya-waston`、`Encoder_Decoder`、`Transformer`
- **框架实现**：带 `_framework` 后缀的文件是用 PyTorch 高层 API 重新实现的版本

## 环境依赖

- Python >= 3.8
- PyTorch（推荐使用 GPU 版本）
- jupyter / notebook（或直接使用 VS Code 打开 `.ipynb`）
- NumPy、Pandas、Matplotlib、Scikit-learn

```bash
pip install torch torchvision numpy pandas matplotlib scikit-learn jupyter
```

## 使用说明

- `Notebook/` 下的文件是《动手学深度学习》的随书代码，配合 https://zh.d2l.ai/ 的章节阅读，按文件名对应查看即可。
- `HW01_COVID-19/curve.ipynb` 是李宏毅机器学习课程的作业，数据 `covid.train.csv`、`covid.test.csv` 已放在同一目录。
- 部分笔记本首次运行会自动下载数据集到 `Notebook/data/` 等目录。

## 说明

- 代码以学习、记录思路为主，没有做工程化整理
- 部分文件带有注释，部分没有
- 持续更新中

## 声明

本仓库代码仅供学习与参考交流使用。
