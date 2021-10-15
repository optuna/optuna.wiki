# Key Goals of Optuna V3
- **Improve stability**
    - Significantly reduce ambiguity in specification
    - Determine whether experimental features should be approved for normal use
- **Open up the development direction to the community**
    - Discuss development issues via public roadmap and GitHub issues
- **Deliver useful features and algorithms to all users**
    - Improve the performance of the default selections
    - Make the benefits of existing features/algorithms available to light users. (Target features/algorithms that users may be unaware of, e.g. multivariate TPE, constant-liar, etc.)


# Body of Roadmap

## **Category**: Change Specifications

***
### Name: Simplify the after_trial arguments [#2936](https://github.com/optuna/optuna/issues/2936)

**Reason**:

Currently, the constraint that a trial in the complete state can never be updated avoids conflicts when multiple workers edit a trial at the same time, and `_CachedStorage` is implemented based on this agreement. Due to that restriction, trials in the complete state cannot be updated.

Due to the above restriction, before putting a trial in the complete state, not completed `FrozenTrial`, state and values are specified separately as arguments of `after_trial` like optuna/study/study.py#L657. If possible, we want to get rid of state and values from the arguments, and pass only `FrozenTrial` to `after_trial`.

**Acceptance Criteria**:

The following can be considered as the main countermeasures.
- We will not work on it.
- Set the state and values into `FrozenTrial` and then pass it to `after_trial`.
- Add attribute/column or define another state which means that the state is complete and the values are committed but they can be modified at that stage.
- Give a timestamp so that trials can be modified after their completion, and update `_CachedStorage` as needed. ref: PR [#1405](https://github.com/optuna/optuna/issues/1405).

The solution will be decided in consideration of the following points from the above countermeasures. Also, the changes have been merged.
- Cost-effectiveness to simplify `after_trial` arguments.
- Use cases for rewriting a complete trial other than this use case.
- Pros/cons of each countermeasure.

***
### Name: Determine the scope of application of _CachedStorage [#2938](https://github.com/optuna/optuna/issues/2938)

**Reason**:

Currently, `_CachedStorage` provides inconsistent functionality due to the following situations:

- `_CachedStorage` only supports `RDBStorage`, because it is necessary to implement several methods to be supported by `_CachedStorage`, and they are only implemented in `RDBStorage`. However, it is possible to input other storages when constructing `_CachedStorage`, and it will cause an error.
- When we pass an instance of `RDBStorage` to `Study`, it is forcibly wrapped in `_CachedStorage`, and it is always `_CachedStorage` internally.

**Acceptance Criteria**:

The solution will be decided in consideration of the following points. Also, the changes have been merged.

- As `_CachedStorage` is not compatible with other storages than `RDBStorage`, we will decide if it will support other storages and how to support other storages.
- The specifications for `get_storage` to convert `RDBStorage` to `_CachedStorage` are well defined.
- Based on the above decision, the implementation of `_CachedStorage` has been decided.
    - If the scope of application is only `RDBStorage`, introduce a mechanism to limit the usage only for `RDBStorage`.
    - If the scope of application includes other storages, consider the implementation method (if the implementation method is the same as the current one, include the arrangement of APIs that the storage must satisfy)

***
### Name: Make a consistent policy for instantiation of storage classes and publicization of private storage accompanying it [#2942](https://github.com/optuna/optuna/issues/2942)

(Blocked by "Determine the scope of application of CachedStorage" [#2938](https://github.com/optuna/optuna/issues/2938))

**Reason**:

Currently, `_CachedStorage` and `InMemoryStorage` are private to users, and it is not expected that users will instantiate them directly using their constructors. However, the handling of instances is inconsistent in the following points:
- `RDBStorage` and `RedisStorage` are public and are expected to be instantiated by users. This is because these two classes cannot specify their functionality by the string argument.
- Since `trial.storage` is public, we can access any instance of storage via the public API.

It is necessary to determine a consistent policy for instantiation of the all storage classes, and to determine their accesses (public/private) of `_CachedStorage` and `InMemoryStorage` based on it.

**Acceptance Criteria**:

The policy will be decided in consideration of the following points. Also, the changes have been merged.
- Consistent policy for instantiation of all storage classes.
- Based on that, their accesses (public/private) of `_CachedStorage` and `InMemoryStorage` have been decided.

***
### Name: Reorganize storages API and make BaseStorage public [#2943](https://github.com/optuna/optuna/issues/2943)

(Blocked by Determine the scope of application of CachedStorage [#2938](https://github.com/optuna/optuna/issues/2938))

**Reason**:

Currently, `BaseStorage` is private to users, and it is not expected that users will inherit `BaseStorage` and implement new storage classes. Also, even if you actually try to implement it, there are many methods that must be implemented, and the requirements that each method must satisfy are unclear. So, there are high hurdles for general users to implement them. By reorganizing the storage API, we want to reduce the number of methods that must be implemented and clarify the requirements that each method must satisfy. After that, we want to make `BaseStorage` public if necessary.

**Acceptance Criteria**:

The storage API will be reorganized from the following viewpoints.
- Check for unnecessary methods and remove if possible
- Confirm if able to reduce the number of methods implemented in the child class, and reduce if possible. PR: # 2994
- Make sure that the conventions that each method must meet are clear, and clarify if necessary.

***
### Name: Reintroduce the feature of n_jobs (multi-thread) [#2937](https://github.com/optuna/optuna/issues/2937)

**Reason**:

The feature of `n_jobs` (multi-thread) was deprecated in [this PR](https://github.com/optuna/optuna/pull/2560) because it is impractical in most use cases and can be reproduced by writing a few lines of code if users want to reproduce the same thing. However, some people on Twitter and 3 people on the PR wanted to reintroduce the feature. Based on the above, it is necessary to consider whether to reintroduce `n_jobs` (multi-thread) or not.

**Acceptance Criteria**:

We would like to make a consensus whether to reintroduce `n_jobs` (multi-thread) or not. If we reintroduce it, we will restore the `n_jobs` (multi-thread) argument. If not, we will consider appropriate alternatives and develop a plan for them. Also, we will decide that Optuna's data structures may continue to support multi-threading.

*** 
### Name: Make suggest API more consistent and improve documentation [#2939](https://github.com/optuna/optuna/issues/2939)

**Reason**:

For Trial's suggest API, a single method called `suggest_int` is provided for integers, while multiple methods such as `suggest_float`, `suggest_uniform`, `suggest_loguniform`, and `suggest_discrete_uniform` are provided for real numbers. Since `suggest_float` is a wrapper for each method, it is possible that the other methods can be removed.

In addition, the suggest API for integers is documented and implemented so that the search space contains the right end point, while that for real numbers does not allow that the search space does not include the right end point.

In addition, `suggest_float` causes an error when a `step` is additionally specified in the same study. In the case of `suggest_int`, no error occurs.This behavior is inconsistent.

In this development item, we will review the problem of consistency in the current suggest API specifications and make corrections to make the behavior consistent.

**Acceptance Criteria**:

Deprecation of `suggest_uniform`, `suggest_loguniform`, and`suggest_discrete_uniform` has been completed. However, the grace period will be longer than that of the normal deprecation.

It is documented that the suggest API for real numbers can include the right end point.

The behavior when a step is additionally specified while the study is in progress has been modified to be consistent between `suggest_int` and `suggest_float`.

***
### Name: Cleanup distributions: FloatDistribution and IntDistribution [#2941](https://github.com/optuna/optuna/issues/2941)

**Reason**:

There are six classes that represent distributions in Optuna. For categorical parameters, `CategoricalDistribution` corresponds. For integer parameters, `IntUniformDistribution` and `IntLogUniformDistribution`. `UniformDistribution`, `LogUniformDistribution`, and `DiscreteUniformDistribution` for floating-point parameters.

`IntLoguniformDistribution` can be seen as a special case of `IntUniformDistribution`. As well, `LogUniformDistribution` and `DiscreteUniformDistribution` as of `UniformDistribution`.

In this issue, we will work on cleaning up distributions to three classes `CategoricalDistribution`, `IntDistribution`, and `FloatDistribution`. We think it improves the user experience because suggest APIs (suggest_categorical, suggest_int, suggest_float) would simply. correspond to distribution names.

**Acceptance Criteria**:

- Introduce `FloatDistribution` and `IntDistribution`.
- Determine and implement the migration method from current storage.
- Deprecate `UniformDistribution`・`LogUniformDistribution`・`DiscreteUniformDistribution`・`IntUniformDistribution`・`IntLogUniformDistribution`.

***
### Name: Consistency across storages when reporting nan/inf using `trial.report` [#2169](https://github.com/optuna/optuna/issues/2169)

**Reason**:
- When using `InMemoryStorage`, nan / inf can be passed in trial.report. On the other hand, when using `RDBStorage`, reporting nan / inf results in an error and is inconsistent.
- When using `RDBStorage`, the error message when reporting nan / inf is derived from the database, making it difficult for the user to debug.

**Acceptance Criteria**:

- The behavior when reporting nan / inf when using each storage is confirmed.
Select one of the following:
    - [1] Make `InMemoryStorage` gives an error when passing nan / inf to `trial.report`.
    - [2] Change the schema so that nan / inf can be stored in `RDBStorage` as well.
    - If [1] is selected above, change the error when nan / inf is reported with `RDBStorage` to something that is easy for the user to understand, and specify the behavior in the document.

- If the current behavior is different from the confirmed specifications and compatibility cannot be ensured, correct it.

***
### Name: Align arguments with create_study and load_study [#2911](https://github.com/optuna/optuna/issues/2911)

**Reason**:

Currently, the orders of arguments are different between `create_study` and `load_study`, although users might think interfaces are the same. In this issue, we consider changing the interface of `create_study` or `load_study` to align them and develop a roadmap for the change.

**Acceptance Criteria**:
- Discuss if we should align interfaces of `create_study` and `load_study`.
- Decide how to introduce the changes less burdensome for users (if we decide to change).
- Make PR(s) with appropriate messages to let users know about the change.

***
### Name: Consider storage that can be easily used with multi-process [#2950](https://github.com/optuna/optuna/issues/2950)

**Reason**:

In the current implementation, there is no option to run Optuna in multiprocess without a setup such as RDB. There is a need for a function that can be executed in a multi process without any special setup.

**Acceptance Criteria**:

We will select a solution from the follows:
- We will not do anything for it.
- ​​Check if the problem in SQLite (Issue: # 820) can be solved, and implement and provide it if possible.
- Implemented and provided within the Optuna module, such as [[RFC] Multiprocess in-memory storage #2759.](https://github.com/optuna/optuna/pull/2759).
- Implemented and provided using 3rd party module such as Dask like [Add Dask integration #2023](https://github.com/optuna/optuna/pull/2023).

The solution will be selected from the following viewpoints, and the scope of change (e.g. whether a major release is required or not) will also be investigated.
- Usability
    - Demand for the functionality
    - Quality of the functionality
    - Environment / conditions that can provide the functionality
- Implementation / maintenance cost

***
### Name: Rename the name of sample_relative [#1996](https://github.com/optuna/optuna/issues/1996)

**Reason**:

Optuna calls `sample_relative` to sample the parameters in the search space, taking into account the correlations between them. However, the name `sample_"relative"` may lead to confusion, because statistics calls the probability distribution of multiple variables a "joint distribution" rather than a "relative distribution". Shouldn't the name `sample_relative` be renamed?
One candidate is `sample_joint`.

**Acceptance Criteria**:

The pros / cons of renaming should be considered from the following perspectives, and if cost-effective, the renamed PR has been merged. During the transition period, both the `sample_relative` and the renamed method name should coexist while two major versions are changed.
- Backward compatibility
- Justification of `sample_joint`
- Usability

***
### Name: Exception/error specification review [#2978](https://github.com/optuna/optuna/issues/2978)

**Reason**:

There is room for improvement in the behavior and specifications of exception / error.

In particular
- Not documented. Therefore, it is ambiguous whether the behavior is a specification.
    - Note: However, documentation is in progress [#1618](https://github.com/optuna/optuna/issues/1618)
- Users get exceptions / errors from different layers for similar operations
    - Example: If you run `Study.tell` twice for the same trial, you will get a `RuntimeError` from storage (this is not documented). On the other hand, if the combination of state and value is bad, `ValueError` will be raised from the study (documented).
- Optuna defines its own exception / error (https://github.com/optuna/optuna/blob/master/optuna/exceptions.py), but the new definition threshold is high and the criteria is not clear.

**Acceptance Criteria**:

As long as it is Python, it is impossible to comprehensively consolidate an exception/error as a specification. The mechanism that can be changed continuously is considered important. So address the following:
- Clarify that undocumented exception / error is not a specification.
- Exception / error as a specification, mainly enumerates exception handling that many users can encounter, and defines the type.
    - Note: Optuna's exception / error document coverage is currently limited and is likely to be substantive. In general, exception handling is an important part of the program, so we will discuss type changes.
- Document the above.
- Correct behavior if necessary, guarantee coverage and behavior by unit test.
- Add or remove new classes as needed. Clarify its merits, define and document your own exception / error definition policy once it is defined.

***

## **Category**: Stabilization

***
### Name: Stabilize _callbacks.py  [#2993](https://github.com/optuna/optuna/issues/2993)

**Reason**:

There are currently two callback functions provided by Optuna, `MaxTrialsCallback` and `RetryFailedTrialsCallback`. In this development item, we will consider removing experimental labels from them.

In particular, there are the following concerns regarding `RetryFailedTrialsCallback`:
- The heartbeat function of `RDBStorage` and `_Cached Storage`, which is the premise of this function, is not sufficiently dog ​​fooded.
- When this function and `GridSampler` are used at the same time, the failed parameter is retried and the grid is consumed at the same time. That is, the failed parameter is preferentially sampled and its grid is no longer evaluated. This problem is similar to the problem with `enqueue_trial` described in "Stabilize study.py".
- The information of intermediate values ​​is not inherited in the trial that is retried by this function.

In this development item, we will consider removing experimental labels after resolving these concerns.

**Acceptance Criteria**:

- If problems are found in the expected use cases of the Heartbeat function, discussions and corrections are being made.
- The behavior when `RetryFailedTrialsCallback` and `GridSampler` are used at the same time has been discussed and corrected appropriately.
- Discussions have been held on whether to inherit intermediate values, and appropriate corrections have been made.
- The PR that removes the experimental label is merged.

***
### Name: Improve visualization consistency and stability [#2893](https://github.com/optuna/optuna/issues/2893) [#2913](https://github.com/optuna/optuna/issues/2913) [#2959](https://github.com/optuna/optuna/issues/2959)

**Reason**:

- Unity between backends: Optuna's visualization features come in two backends: `plotly` and `matplotlib`. The implementation with `matplotlib` follows the implementation in `plotly`. Due to different backends, the generated plots may not match. Also, the test granularity varies between backends, and `matplotlib` tests are weak.
- Unity within the backend: Even with the same backend, the color scale may be different depending on the plot method from the following perspectives.
    - Consistency: color scheme, function
    - Stability: countermeasures for outliers and conditional parameters, enhancement of  `matplotlib` testing.
- Since `matplotlib` backend visualization was introduced as an experimental feature, it has incorporated bug reports and PRs for improvement and has become stable as a feature.
- The log message that `matplotlib` backend visualization is experimental is complicated.

**Acceptance Criteria**:

- The number of `matplotlib` tests has increased to the same extent as `plotly`.
If the test cannot be added due to technical or other factors, the generated document is checked during the review of the PR.
- The generated graph has the same color scheme and appearance regardless of the backend.
- The same color scale is used between each plot.
- The handling of outliers and conditional parameters is the same for both backends.
- Functions implemented in `plotly` are also implemented in `matplotlib`.
- The experimental of the following method in `visualization.matplotlib` is removed.
    - `plot_parallel_coordinate`
    - `plot_optimization_history`
    - `plot_intermediate_values`
    - `plot_slice`
    - `plot_edf`
    - `plot_pareto_front`
    - `plot_param_importances`
    - `is_available`

***
### Name: Stabilize progress bar [#2892](https://github.com/optuna/optuna/issues/2892) [#2957](https://github.com/optuna/optuna/issues/2957) [#2958](https://github.com/optuna/optuna/issues/2958)

**Reason**:

- Since it was introduced as an experimental feature, it has been stable as a feature by incorporating bug reports and PRs for improvement.
- There is a problem that the log message of being experimental is complicated and difficult to read.
- When `timeout` is specified without specifying `n_trials` in the argument of `study.optimize`, it can be displayed in principle, but the progress bar is not displayed even if `show_progress_bar = True`.
- If `show_progress_bar = True` is set without specifying `n_trials`, the progress bar is not displayed, but only the execution time is displayed. However, this behavior is not well known to users, that is, not documented.

**Acceptance Criteria**:

- After discussing the behavior in the following cases, corrections are made as necessary.
    - When `n_trials = None` and timeout is an integer value.
    - When `n_trials = None` and `timeout = None`.
- Tests have been added, such as whether the standard output is in the expected format.
- After discussing the operation in the following cases, corrections are made as necessary.
    - `n_jobs! = 1` and single process
    - `n_jobs! = 1` and multi-process (distributed optimization)
- The experimental label is removed.

***
### Name: Stabilize optuna.integration.allennlp [#2901](https://github.com/optuna/optuna/issues/2901)

**Reason**:

Optuna integration for AllenNLP was initially introduced in v1.4.0 and some features/improvements have been made as experimental features so far. A tutorial for using Optuna with AllenNLP is hosted on AllenNLP official guide (https://guide.allennlp.org/hyperparameter-optimization) and AllenNLP users are using it (thanks so much!).
For Optuna v3, we consider whether it is possible to make them stable.

**Acceptance Criteria**:

- Adding support for pruning in distributed training (Support AllenNLPPruningCallback in distributed configuration [#2796](https://github.com/optuna/optuna/pull/2796))
- Making sure whether we have to introduce breaking changes for supporting multi-objective optimization
- Remove the experimental label from AllenNLP integrations

***
### Name: Stabilize plot_pareto_front [#2973](https://github.com/optuna/optuna/issues/2973)

**Reason**:

Stable API of multi-objective optimization has been available since [Optuna v2.4.0](https://github.com/optuna/optuna/releases/tag/v2.4.0), but the visualization for multi-objective optimization, i.e., `optuna.visualization.plot_pareto_front` and `optuna.visualization.matplotlib.plot_pareto_front`, are still experimental.

**Acceptance Criteria**:

- Argument specifications are fixed: `target_names`, `include_dominated_trials`, `axis_order`.
- There is a prospect of function expansion: 
    - (Example 1) Whether to specify target in the future like other plot functions, and if there is a problem to do so.
    - (Example 2) Correspondence to `constraints_func`
    - (Example 3) Support for search history animation as proposed in #2397
- The behavior when the number of dimensions of the objective values increases has been verified. (Example) Is it okay to make an error in 4 dimensions or more?
- Tests are covered for the specifications determined above.
- Verification in various environments: jupyter notebook, jupyter lab, google colab. Currently, the 3D plot is not displayed in jupyter lab.

***
### Name: Stabilize study.py [#2955](https://github.com/optuna/optuna/issues/2955)

**Reason**:

In this issue, we consider releasing a stable version of methods in `study.py`: `enqueue_trial`, `add_trial`, `add_trials`, and `copy_study`. For `enqueue_trial` and `copy_study`, we need to discuss/fix the followings:

- `enqueue_trial`
    - It should allow us to specify attributes other than `params` (such as `user_attr`).
    - We should change that an enqueued param is ignored when it is out of range of a parameter distribution. It seems appropriate to change the behavior so that it prioritizes an enqueued param.
    - When `enqueue_trial` and `GridSampler` are used simultaneously, parameters on a grid are overwritten by `enqueue_trial`. We need to change the behavior so that all parameters in a grid are used.
- `copy_study`
    - We need to clarify the specification when copy_study is invoked for a running study.

**Acceptance Criteria**:

- It is being checked to see if there are any requests for improvement or items that need to be discussed.
- If there are items to be considered, the discussion of these items has been completed.
- If there are items to be fixed, merge PRs to reflect modifications for them.
- Decide if we release a stable version of each method.
- Remove experimental labels from methods we decide to release.

***
### Name: Stabilize create_trial [#2956](https://github.com/optuna/optuna/issues/2956)

**Reason**:

Check whether it is possible to remove the experimental annotation for using `create_trial` in combination with `add_trial` in `study.py`. If it is judged that stabilization is possible, remove the experimental annotation.

**Acceptance Criteria**:

If the experimental annotation for `add_trial` (and `add_trials`) in `study.py` is resolved, a PR to delete the experimental annotation for `create_trial` is created and merged.

***

## **Category**: Change Default

***
### Name: Change default sampling algorithm [#2964](https://github.com/optuna/optuna/issues/2964)

**Reason**:

`TPESampler` offers several options that can improve performance in many use cases. On the other hand, the default settings haven't changed much since the first release, limiting the number of users who are benefiting from algorithmic improvements.

In addition, there is room for improvement in the behavior when the search space changes during optimization. Specifically, currently, when the search space changes during optimization, it falls back to independent sampling, but this can be avoided by modifying the `TPESampler`.

This development item examines these TPE settings, which benefit the most to Optuna users, and changes the default settings as needed.

**Acceptance Criteria**:

- Collect comprehensive benchmarks for the important options, e.g., `multivariate`, `group`, and `constant_liar`.
- Identify the cause of the reported benchmark results and improve as needed: [TPE performs poorly compared to the TPE in BOHB #2871](https://github.com/optuna/optuna/issues/2871)
- Conduct speed benchmarks to confirm the speed degradation is acceptable.
- Add the specification of the behavior of `n_startup_trials` with `multivariate`, `group`, and `constant_liar` options to the document.
- Stabilize `multivariate`, `group`, and `constant_liar` options.
- Change the behavior to keep the relative sampling even if the search space changes.
Merge the PR to change the default setting.

***
### Name: Change default pruning algorithm [#2906](https://github.com/optuna/optuna/issues/2906)

**Reason**:

Although `HyperbandPruner` is expected to have higher performance than `MedianPruner`, its popularity has not been high since its introduction in Optuna v2.

In this development item, the potential of `HyperbandPruner` as the default pruning algorithm will be re-examined and the default settings changed if necessary.

**Acceptance Criteria**:

- Compare the performances of all pruners on some benchmark tasks.
- Verify the superiority of `HyperbandPruner` based on the benchmark results.
- The PR to change the default pruner is merged if we confirm that `HyperbandPruner` outperforms `MedianPruner`.

***
### Name: Change the default independent_sampler of CmaEsSampler [#2951](https://github.com/optuna/optuna/issues/2951)

**Reason**:

`CmaEsSampler` can sample numerical values, but not categorical values. Currently, when trying to sample from a categorical distribution, the sampler specified in `independent_sampler` will be called instead, and `RandomSampler` will be called with the default setting. 

If a more appropriate `independent_sampler` is specified by default, it may be possible to recommend `CmaEsSampler` for problems involving categorical values.

**Acceptance Criteria**:

Appropriate independent_sampler is specified by default from the following points of view:
- Execution speed
- Convergence speed and stability
- Easy for users to understand

***

## **Category**: Others

***
### Name: Unify BaseStudy and Study and remove BaseStudy [#2949](https://github.com/optuna/optuna/issues/2949)

**Reason**:

Optuna has a base class `BaseStudy`, which is inherited by `Study`. There are not any classes other than `Study` inherits `BaseStudy`.

`BaseStudy` is only for `Study` and we think it would be better to unify them and delete a base class.

**Acceptance Criteria**:

- Investigate for any impact by removing `BaseStudy`
- If it is confirmed that there is no user impact or it is sufficiently small, `BaseStudy` has been removed and the code has been ported.

***
### Name: Increase the flow line / description / tutorial to functions that make optimization more efficient [#2497](https://github.com/optuna/optuna/issues/2497) [#2622](https://github.com/optuna/optuna/issues/2622) [#2940](https://github.com/optuna/optuna/issues/2940)

**Reason**:

- New features are introduced in the release notes when Optuna is released. However, when the new function is updated, it is not reflected in the past release note, so it is not suitable as a place to describe the function you want to appeal.

- It is easier to imagine a use case if you explain it with context in a tutorial etc.

**Acceptance Criteria**:

- Each tutorial is linked at least once from the documentation of the features used in that tutorial.
- Tutorials and FAQs for the functions you want to recommend have been added.
    - Multivariate TPE
    - Constant-liar
    - Sampler comparison table
    - Constrained optimization

***
### Name: Clean up deprecated features [#2902](https://github.com/optuna/optuna/issues/2902)

**Reason**:

There are several methods/classes annotated with `@deprecated` in Optuna. Consider whether they should be removed or when to remove them.

**Acceptance Criteria**:

- List deprecated features and their `removed_version`, which defines the version of the implementation should be left, are confirmed.
- If there are methods/classes whose `removed_version` are less than v3.0.0 (deprecated in before v2.0.0), those code and tests have been removed.

***
### Name: Review core function testing strategy [#2974](https://github.com/optuna/optuna/issues/2974)

**Reason**:

Thanks to the development community, Optuna is growing continuously. Along with the growth of the code base, the test code is increasing as well. [CONTRIBUTION.md](https://github.com/optuna/optuna/blob/master/CONTRIBUTING.md#unit-tests) mentions the necessity of test code, but it doesn't explain how we test the code. The lack of a test policy will increase the maintenance costs of the tests.

In this development item, we review the test strategy in Optuna and create the policy of unit tests.

**Acceptance Criteria**:

- Create common awareness and documentation of test policies:
    - (Example) If it is possible to test from a public API, give priority to that and omit the internal API test.
    - (Example) Apply parametrize when multiple test cases use the same input
    - (Example) Search performance test using benchmark function is not performed in optuna/tests, but will be examined separately.
- With the above policy, we will review the tests of `Study`, `Trial`, `Storage`, `Sampler`, and `Pruner`, which are the main components of Optuna. Specifically, create an issue for each component and discuss the following:
    - Correspondence between code and test
    - List of test cases to be added, integrated, and deleted. However, tests/multi_objective_tests is deprecated, so it is out of scope.
