## Step 6: Evaluation Against the Truth Set

### Commands

This command was executed within a shell script to run the Python evaluation script, comparing the gently filtered variant call set 'gentle_filtered.vcf.gz' against the benchmark truth set 'truth_snps.vcf' to calculate true positives, false positives, false negatives, precision, recall, and F1 metrics, saving the output to the gentle_eval_out directory.

```
python3 evaluate_snps_v4.py \
  --truth truth_snps.vcf \
  --calls gentle_filtered.vcf.gz \
  --all-samples --tag gentle --outdir gentle_eval_out
```


The stringent filter command was executed within a shell script to run the Python evaluation script, comparing the stringently filtered variant call set 'stringent_filtered.vcf.gz' against the benchmark truth set 'truth_snps.vcf' the output to the stringent_eval_out directory.

```
python3 evaluate_snps_v4.py \
  --truth truth_snps.vcf \
  --calls stringent_filtered.vcf.gz \
  --all-samples --tag gentle --outdir stringent_eval_out
```

Filtering the raw variants across these distinct tiers facilitates a side-by-side performance comparison using the evaluation scripts.

```
python3 evaluate_snps_v4.py \
  --truth truth_snps.vcf \
  --calls yeast_samples_raw.vcf.gz \
  --all-samples --tag raw --outdir raw_eval_out
```

## Directory structure

From `this folder` that holds all my analysis, here is the directory structure:

```
tree .
```

Gentle
<img width="724" height="448" alt="image" src="https://github.com/user-attachments/assets/d6ab81a4-bf13-4354-ab55-3b0f129e84e5" />

Stringent
<img width="726" height="448" alt="image" src="https://github.com/user-attachments/assets/1282431c-b8b8-4993-b335-7997ee8d6767" />


### Results

| Sample | Filter | TP | FP | FN | Precision | Recall | F1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | raw | 4875 | 0 | 125 | 1.0000 | 0.9750| 0.9873 |
| A | gentle | 4864 | 0 | 136 | 1.0000 | 0.9728 | 0.9862 |
| A | strict | 4772 | 0 | 228 | 1.0000 | 0.9767 | 0.9516 |
| B | raw | 4422 | 23 | 578 | 0.9948 | 0.8844 | 0.9364 |
| B | gentle | 4419 | 0 | 581 | 1.0000 | 0.8838 | 0.9383 |
| B | strict | 4347 | 0 | 653 | 1.0000 | 0.8694 | 099301 |
| C | raw | 4871 | 2 | 129 | 0.9996 | 0.9742 | 0.9867 |
| C | gentle | 4865 | 0 | 135 | 1.0000 | 0.9730 | 0.9863 |
| C | strict | 4772 | 0 | 228 | 1.0000 | 0.9544 | 0.9767 |
| D | raw | 4859 | 15 | 141 | 0.9969 | 0.9695 | 0.9751 |
| D | gentle | 4851 | 1 | 149 | 0.9998 | 0.9702 | 0.9848 |
| D | strict | 4761 | 0 | 239 | 1.0000 | 0.9522 | 0.9755 |