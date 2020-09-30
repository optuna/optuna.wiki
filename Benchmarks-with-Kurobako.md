Here we show a few, not exclusive benchmarks of Optuna hyperparameter optimization. We expect this to help you understand which combination of sampling algorithms and pruning algorithms best suits your problem.

We use **[sile/kurobako](https://github.com/sile/kurobako)** (kurobako means "black box" in Japanese).
Those who are familiar with Japanese, we would highly recommend https://search.ieice.org/bin/pdf_link.php?category=D&lang=J&year=2020&fname=j103-d_9_615&abst= as a guideline.

## Benchmark

### How to Run

Below is the example script to run the benchmark of `optuna.samplers.TPESampler` and `optuna.pruners.NopPruner`.
The first argument is required if your kurobako installation path is not in `$PATH`.
Note that the below script is for kurobako v0.1.

```
$ sh ./runner.sh <directory of kurobako command>
```

<details>
<summary>Click to toggle contents of shell script</summary>

```shell
#!/bin/bash

name=tpe_nop
MIN_RESOURCE=1
MIN_RESOURCE_HPO=1
MIN_RESOURCE_NAS=4
REDUCTION_FACTOR=3
N_WARMUP_STEPS=40
N_RUN=100
BUDGET=80
BUDGET_HPO=80
BUDGET_NAS=120
INPUT_DIR=data
OUTPUT_DIR=results
sampler_list=(tpe)
pruner_list=(nop)
problem_list=(hpobench nasbench)
K_PATH="$1"

mkdir -p "${OUTPUT_DIR}" 2>/dev/null
mkdir -p "${OUTPUT_DIR}"/studies/${name}
echo -n >| "${OUTPUT_DIR}"/studies/${name}/studies_${name}.json

for problem in "${problem_list[@]}"; do
  echo -n >| "${OUTPUT_DIR}"/solvers.json
  echo -n >| "${OUTPUT_DIR}"/problems.json

  if [ "${problem}" == hpobench ]; then
    datasets=(
      "${INPUT_DIR}"/fcnet_naval_propulsion_data.hdf5
      "${INPUT_DIR}"/fcnet_parkinsons_telemonitoring_data.hdf5
      "${INPUT_DIR}"/fcnet_protein_structure_data.hdf5
      "${INPUT_DIR}"/fcnet_slice_localization_data.hdf5
    )
    MIN_RESOURCE=${MIN_RESOURCE_HPO}
    BUDGET=${BUDGET_HPO}
  elif [ "${problem}" == nasbench ]; then
    datasets=(
      "${INPUT_DIR}"/nasbench_full.bin
      # "${INPUT_DIR}"/nasbench_only108.bin
    )
    MIN_RESOURCE=${MIN_RESOURCE_NAS}
    BUDGET=${BUDGET_NAS}
  elif [ "${problem}" == sigopt ]; then
    datasets=(
      rosenbrock-log
      six-hump-camel
    )
  fi

  if [ "${problem}" == hpobench ] || [ "${problem}" == nasbench ]; then
    for dataset in "${datasets[@]}"; do
      "${K_PATH}"kurobako problem "${problem}" "${dataset}" | tee -a "${OUTPUT_DIR}"/problems.json
    done
  elif [ "${problem}" == sigopt ]; then
    for dataset in "${datasets[@]}"; do
      "${K_PATH}"kurobako problem "${problem}" "${dataset}" | tee -a "${OUTPUT_DIR}"/problems.json
    done
  fi

  for sampler in "${sampler_list[@]}"; do
    for pruner in "${pruner_list[@]}"; do
      "${K_PATH}"kurobako solver --name "${sampler}"-"${pruner}" optuna \
        --loglevel debug \
        --sampler "${sampler}" \
        --skopt-base-estimator GP \
        --pruner "${pruner}" \
        --hyperband-min-resource ${MIN_RESOURCE} \
        --hyperband-reduction-factor ${REDUCTION_FACTOR} \
         --median-warmup-steps ${N_WARMUP_STEPS} \
    | tee -a "${OUTPUT_DIR}"/solvers.json
  done

  "${K_PATH}"kurobako studies \
    --solvers $(cat "${OUTPUT_DIR}"/solvers.json) \
    --problems $(cat "${OUTPUT_DIR}"/problems.json) \
    --repeats ${N_RUN} \
    --budget ${BUDGET} \
  >> "${OUTPUT_DIR}"/studies/${name}/studies_${name}.json
done
done

mkdir -p "${OUTPUT_DIR}"/results/${name}
cat "${OUTPUT_DIR}"/studies/${name}/studies_${name}.json | "${K_PATH}"kurobako run --parallelism 10 > "${OUTPUT_DIR}"/results/${name}/result_${name}.json

mkdir -p "${OUTPUT_DIR}"/reports/${name}
cat "${OUTPUT_DIR}"/results/${name}/result_${name}.json | "${K_PATH}"kurobako report > "${OUTPUT_DIR}"/reports/${name}/report_${name}.md
```

</details>

### 1. [`optuna.samplers.RandomSampler`](https://optuna.readthedocs.io/en/latest/reference/generated/optuna.samplers.RandomSampler.html#optuna.samplers.RandomSampler)

- Optuna: v2.0.0
- kurobako: v0.1.14

![hpo-bench-naval-77d6558d0ea51787e1ad60be3e50c393a3e370ad812d5e1fdb2f5ca5c69a644d](https://user-images.githubusercontent.com/16191443/93298458-359eb900-f82e-11ea-9b54-cc2e2f7fa621.png)
![hpo-bench-parkinson-b25702872d95f2a0d9b2d38f9f90e5950cdc0efa2da7c2954294ee7b23efc278](https://user-images.githubusercontent.com/16191443/93298467-36cfe600-f82e-11ea-8ce5-ec74cdf7d169.png)
![hpo-bench-protein-bba52364e4b4ec03003330070d0755e637eabb669ee5864ed4eec521bee215c6](https://user-images.githubusercontent.com/16191443/93298473-37687c80-f82e-11ea-9890-88e2318d77c9.png)
![hpo-bench-slice-88a2191f9b676e7878d93c8905ffde539488937a81829a0297ff7ef833fa76ae](https://user-images.githubusercontent.com/16191443/93298477-38011300-f82e-11ea-9e85-c12f6b79c0ab.png)
![nasbench-a-9c7ea8bffeac222495d24726b4db8f790031db67987031175788d150893e53bb](https://user-images.githubusercontent.com/16191443/93298480-39324000-f82e-11ea-9ff1-0f54fd17dc3c.png)


### 2. [`optuna.samplers.TPESampler`](https://optuna.readthedocs.io/en/latest/reference/generated/optuna.samplers.TPESampler.html)

- Optuna: v2.0.0
- kurobako: v0.1.14

![hpo-bench-naval-77d6558d0ea51787e1ad60be3e50c393a3e370ad812d5e1fdb2f5ca5c69a644d](https://user-images.githubusercontent.com/16191443/93296607-86141780-f82a-11ea-946a-c8310a665dbf.png)
![hpo-bench-parkinson-b25702872d95f2a0d9b2d38f9f90e5950cdc0efa2da7c2954294ee7b23efc278](https://user-images.githubusercontent.com/16191443/93296608-87454480-f82a-11ea-851e-de0ddb4e5c00.png)
![hpo-bench-protein-bba52364e4b4ec03003330070d0755e637eabb669ee5864ed4eec521bee215c6](https://user-images.githubusercontent.com/16191443/93296610-87dddb00-f82a-11ea-9ba0-d0c4e2b9b8e3.png)
![hpo-bench-slice-88a2191f9b676e7878d93c8905ffde539488937a81829a0297ff7ef833fa76ae](https://user-images.githubusercontent.com/16191443/93296611-88767180-f82a-11ea-981d-2336da138956.png)
![nasbench-a-9c7ea8bffeac222495d24726b4db8f790031db67987031175788d150893e53bb](https://user-images.githubusercontent.com/16191443/93296614-89a79e80-f82a-11ea-9ac5-91d4280eec1a.png)


### 3. [`optuna.samplers.CmaEsSampler`](https://optuna.readthedocs.io/en/latest/reference/generated/optuna.samplers.CmaEsSampler.html)

- Optuna: v2.1.0
- kurobako: v0.2.6

**Note**: `consider_pruned_trials=True`


![hpo-bench-naval-ddecd9410805f2a70a5be7c2d5627c3b8b7af26160dbad87f5197a6a11d5f1b3](https://user-images.githubusercontent.com/16191443/94638841-cd63d300-0315-11eb-9391-2a8a4d61c8be.png)
![hpo-bench-parkinson-c54587a492ee2045a50b6b9c5db265781435c0610625a77256bad107e726d964](https://user-images.githubusercontent.com/16191443/94638842-cdfc6980-0315-11eb-9c1a-8be442f4ed62.png)
![hpo-bench-protein-71dc1cce554890df75bc2b292694102521136a26a8afd6107e56672a1f9c9e54](https://user-images.githubusercontent.com/16191443/94638846-ce950000-0315-11eb-8cf5-2fcce1822544.png)
![hpo-bench-slice-c4296ca79fed7b86790575cb9c5b2dab8426fd1c9b028ea209def49e73d5cb70](https://user-images.githubusercontent.com/16191443/94638848-cf2d9680-0315-11eb-8e24-b4cabf43c8e5.png)
![nasbench-a-f7734d47490690221086445e6217606ba300517d8fedeca9b94637ca6f49a6e9](https://user-images.githubusercontent.com/16191443/94638839-cc32a600-0315-11eb-86d0-28ec7124cc67.png)