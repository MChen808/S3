# [AAAI-2026] $\textbf{S}^\textbf{3}$: Spiking Neurons as an Isolating Segmenter for Brain Signal Decoding


## 🚀 Introduction

This repository accompanies the [AAAI-2026 paper](https://ojs.aaai.org/index.php/AAAI/article/view/38869).
<img src="./readme_img/method.jpg" width="100%" style="display: block; margin: 0 auto;">

Here, we leverage **spiking neurons** as an isolating segmenter for brain signal decoding. This segmenter considers subject- and task-level variability, thus providing adaptive segmentation for different brain signals. Most importantly, it exploits the unique **reset mechanism** of spiking neurons to enforce temporal pattern isolation for the generation of each segmentation point.

<img src="./readme_img/first_figure.jpg" width="60%" style="display: block; margin: 0 auto;">


## 📦 Requirement

Key packages:
- python 3.10
- torch (any >=2.0 version, match your cuda)
- spikingjelly==0.0.0.0.14

You may install the required packages by:
```commandline
pip install -r requirements.txt
```



## 🔑 Usage

#### 1. Download data:
All datasets used are public on the internet for easy download.

#### 2. Prepare the brain decoder:
Base weights of [*CBraMod*](https://github.com/wjq-learning/CBraMod) should be loaded for further finetuning.

#### 3. Process the data:
Run scripts in `data_process/`.

#### 4. Run the main script:
```commandline
python main.py  # train the SNN and the brain decoder iteratively
python main.py --frozen_ann  # froze the brain decoder, train the SNN only
python main.py --frozen_snn  # froze the SNN, train the brain decoder only
python main.py --eval  # froze both the SNN and the brain decoder, for evaluation
```

## 🌟 Training Trivia, Checkpoint, and Reproduction

First, unfreeze the ANN and freeze the SNN. Train the foundation model, CBraMod, to a good level of performance, say, around 90% of their reported best performance.

Second, freeze the ANN and unfreeze the SNN. Train the SNN to learn good segmentation points or good initial parameter values. Now the model's performance might be better.

Third, try to unfreeze the ANN and the SNN simultaneously to push the model toward optimality. Maybe a lower learning rate would help.

Fourth, if the third step degrades performance, alternately unfreezing one model and freezing the other might help. It feels like going up the stairs, one step at a time.

Fifth, adaptively adjusting the learning rate to control the magnitude of parameter updates is important.

> Hence, S3 at least reaches the performance of CBraMod.

All checkpoints can be downloaded from [Google Drive](https://drive.google.com/drive/folders/1d-V8FeCPh5eD2wslFmeCTq7N2Cwl46DA?usp=drive_link). 

In the `main.py`, activating `--eval` would freeze all parameters and implement for one epoch to produce output metrics. Remember to load checkpoints by `--ckpt_snn` and `--ckpt_ann`.




## 📄 Citation

If you find this code helpful, we would appreciate it if you cite our paper:
```bibtex
@inproceedings{zheng2026s3,
    title = {S³: {Spiking} {Neurons} as an {Isolating} {Segmenter} for {Brain} {Signal} {Decoding}},
    author = {Zheng, Qian and Chen, Ming and Zhao, Sha and Gu, Shi and Lin, Peng and Ma, De and Tang, Huajin and Pan, Gang},
    booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
    year={2026},
    url={https://ojs.aaai.org/index.php/AAAI/article/view/38869}
}
```
