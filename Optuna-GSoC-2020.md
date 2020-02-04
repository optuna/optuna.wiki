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


# Create integration modules for other Open Source Projects -- Crissman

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

# Implement a pruner based on learning curve prediction

* Optuna has a feature called pruning, which automatically stops unpromising trials at the early stages of the training.
*We would like to create a new pruner based on learning curve prediction. It performs the of following two functionalities:
 * predict final scores from intermediate scores,
 * determine whether the current trial should be pruned based on the prediction.
* Here is a candidate algorithms of learning curve prediction: http://aad.informatik.uni-freiburg.de/papers/15-IJCAI-Extrapolation_of_Learning_Curves.pdf
* We’d like to implement a practical pruner in terms of execution speed and accuracy of prediction.
## Mentors
Crissman-san, Vincent-san, Yanase
## Difficulty and Requirements
Medium - Hard
You need know:
* Python
* Numpy
* Machine Learning code basics
## First Steps
* Read the implementation of the existing pruners (e.g., MedianPruner and SuccessiveHalvingPruner).
* You are encouraged to create a sample pruner, e.g., a pruner which predicts learning curves using linear regressors. 
* Read the algorithm proposed in the paper (http://aad.informatik.uni-freiburg.de/papers/15-IJCAI-Extrapolation_of_Learning_Curves.pdf).
* Read the author implementation (https://github.com/automl/pylearningcurvepredictor).
* Check a dataset for learning curve prediction (https://github.com/automl/LCBench).
* Create some code designs.

## Why this is cool
Challenge: Learning curve predictionの実行時間を抑え、HPO全体でみたときにタスクを高速化すること
特定のタスクに依存しないアルゴリズムの実装

# Implement a sampler based on GP-BO without heavy dependencies--Sano-san

## Description
Optuna supports multiple sampling algorithms such as TPE or CMA-ES. Although Bayesian Optimization based on Gaussian Process (GP-BO), which is one of most popular algorithms for hyperparameter optimization, is also supported, it internally invokes scikit-optimize. Having Optuna’s own implementation of GP-BO instead of wrapping another library would make Optuna more efficient and extensible. 

In this project, you will implement a new sampler class based on GP-BO. The sampler should meet the following requirements:
the sampler is a subclass of `optuna.samplers.BaseSampler`,
the sampler shows comparable performance with TPE (the default algorithm of Optuna) on multiple benchmark tasks, without tuning any hyper-hyper parameter,
the sampler is compatible with the basic parameter types of Optuna: float (uniform), integer, categorical, discrete float, and log-scale of float,
the sampler is compatible with distributed optimization,
kernels and acquisition function of the sampler are customizable,

[Optional] Based on the new sampler class, you are encouraged to implement state-of-the-art bayesian optimization algorithms such as:
Bayesian Optimization with Unknown Search Space
Scalable Global Optimization via Local Bayesian Optimization

## Mentors
TBD

## Difficulty and Requirements
Medium - Hard
You need to know:
Python,
the theory of bayesian optimization.
## First Steps
Try Optuna.
Go through the document and/or implementation of samplers and understand how to implement a sampling algorithm. You are encouraged to write an example of a sampler class implementing either of the following algorithms and share it with us. The class may not be production-ready, i.e., it may be incompatible with categorical kernels, custom acquisition functions, or distributed optimization.
simple Bayesian Optimization based on Gaussian Process,
BOHB,
Population-based Training,
Bayesian Optimization with Unknown Search Space,
Scalable Global Optimization via Local Bayesian Optimization,
any other state-of-the-art algorithm for hyperparameter optimization

## Why this is cool
TBD
