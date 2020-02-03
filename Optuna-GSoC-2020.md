# Improve documentation/technical writing

Assist in the updating of the Optuna documentation, such as:
* Create a tutorial about user-defined pruners
* Create a document about sampling/pruning algorithms
* Create a document to clarify InMemoryStorage
* Create documentation in another major language (Mandarin, Spanish, Japanese, Korean…)

## Mentors

@Crissman

## Difficulty and Requirements

**Easy to Medium**

You need know:

* Python
* Hyperparameter optimization basics
* Sphinx-docs (optional)

## First Steps

Survey the Optuna documentation and compare with documentation for other hyperparameter optimization frameworks. Note what you feel is a clear explanation and inconsistencies in the Optuna documentation, then improve the Chainer documentation.

## Why this is cool

Hyperparameter optimization is critical to many complex algorithms, and many users are not aware that automated programs like Optuna are available. By improving the Optuna documentation, you will help users understand how to improve the performance of their algorithms without doing fiddly manual tuning. Learn to work with self-documenting code in a large open-source project. Build relationships with coders in a top tier startup in Japan.


Create integration modules for other Open Source Projects -- Crissman

Optuna has integration modules for PyTorch, TensorFlow, Keras, SciKit-Learn, and several other Open Source projects. We would like to increase the number of Open Source projects for which Optuna has a custom module to allow for easy integration. This could include creating pruner integrations similar to the existing modules or making new integrations, such as implementing a callback to export data to another framework like MLFlow or TensorBoard.

## Mentors

@Crissman

## Difficulty and Requirements

**Medium to Hard**

You need know:

* Python
* Hyperparameter optimization basics
* Open Source projects

## First Steps

Look at the existing Optuna integration modules, and review other popular Open Source projects to see which have hyperparameters or could provide additional functionality to Optuna.

## Why this is cool
You’ll work with both Optuna and other Open Source projects, and each integration module you create will make both Optuna and the other project more useful. Build relationships with coders in a top tier startup in Japan.

# Implement a pruner based on learning curve prediction (c.f., -- Yanase https://github.com/microsoft/nni/blob/master/docs/en_US/Assessor/CurvefittingAssessor.md)

OptunaにはPruningという、Trialの中間結果（e.g., ニューラルネットワークの学習曲線）を見て、見込みのないTrialを取りやめる機能がある
Optuna has a feature called pruning, which automatically stops unpromising trials at the early stages of the training.
本タスクでは、これまでの中間結果から最終結果を予測する機能と、その予測に基づいてTrialを止めるかどうか判断する機能を持つPrunerを実装する
We would like to create a new pruner based on learning curve prediction. It has following features:
- predict final scores from intermediate scores,
- determine whether the current trial should be pruned based on the prediction.
予測に基づくPruningのアルゴリズムには、例えば（http://aad.informatik.uni-freiburg.de/papers/15-IJCAI-Extrapolation_of_Learning_Curves.pdf）や () がある。(複数あげたほうが良い？）
Candidate algorithms of learning curve prediction are as follows:
- http://aad.informatik.uni-freiburg.de/papers/15-IJCAI-Extrapolation_of_Learning_Curves.pdf
- ...
実行速度、予測の正確性の観点から、実用的なPrunerを実装する
We’d like to implement a practical pruner in terms of execution speed and accuracy of prediction.
（分散実行という要件もあった…）
# Mentors
(どれも担当できるチームメンバ全員書くのでは？ つまり Crissman-san, Vincent-san, Yanase)
# Difficulty and Requirements
Medium - Hard
You need know:
Python
Numpy
Machine Learning code basics
# First Steps
既存のPrunerの実装を確認する
Read the implementation of the existing pruners (e.g., MedianPruner and SuccessiveHalvingPruner).
Learning Curveを線形回帰で予測するカスタムPrunerを作る（例えば、線形回帰して既存のBest Scoreを下回るなら、枝刈りする）
You are encouraged to create a sample pruner, e.g., a pruner which predicts learning curves using linear regressors. 
論文(http://aad.informatik.uni-freiburg.de/papers/15-IJCAI-Extrapolation_of_Learning_Curves.pdf) を読んでアルゴリズムを理解する
Read the algorithm proposed in the paper (http://aad.informatik.uni-freiburg.de/papers/15-IJCAI-Extrapolation_of_Learning_Curves.pdf).
設計案を複数作る
Create some code designs.
# Why this is cool
Challenge: Learning curve predictionの実行時間を抑え、HPO全体でみたときにタスクを高速化すること
特定のタスクに依存しないアルゴリズムの実装
コメント
TrialのSuspend /. Resumeが無いとOptunaに実装できないのではという気がしてきた
SHAのときと同じように suspend を promoteに置き換えればよいか

# Implement a sampler based on GP-BO without heavy dependencies--Sano-san

# Description
Optuna ではサンプリングアルゴリズムを切り替えることができる。Gaussian Process もサポートされているものの、skopt をラップする形になっている。
本タスクでは拡張性の高い Gaussian Process ベースの sampler class を実装する。
要件
compatible with the basic parameter types of Optuna: float (uniform), integer, categorical, discrete float, and log-scale of float,
compatible with distributed optimization,
Kernels of Gaussian Process are customizable
Optional
Based on the class above, implement state-of-the-art bayesian optimization algorithms such as:
Bayesian Optimization with Unknown Search Space
Scalable Global Optimization via Local Bayesian Optimization
# Mentors
全員？
# Difficulty and Requirements
Medium - Hard
You need to know:
Python
The theory of bayesian optimization
# First Steps
Try Optuna.
Go through the document and/or implementation of samplers and understand how to implement a sampling algorithm. You are encouraged to write an example of sampler class implementing either of the following algorithms and share it with us. The class should inherit optuna.samplers.BaseSampler. The class may not be production-ready, i.e., it may be incompatible with categorical kernels, custom acquisition functions, or distributed optimization.
simple Bayesian Optimization based on Gaussian Process,
BOHB
Population-based Training
Bayesian Optimization with Unknown Search Space
Scalable Global Optimization via Local Bayesian Optimization
any other state-of-the-art algorithm for hyperparameter optimization

（実装しながら非自明な箇所を開発者とディスカッションできると良さそう）
# Why this is cool
Challenging: 複雑な gaussian process & bayesian optimization の仕組みをシンプルで拡張性の高いインタフェースに落とす
