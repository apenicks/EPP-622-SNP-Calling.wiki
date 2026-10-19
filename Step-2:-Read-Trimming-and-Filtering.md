## Step 2: Read Trimming and Filtering (fastp)

### Commands

Shell script created in 'nano' to execute 'fastp' adapter and quality trimming, incorporating the '-g' flag for automatic poly-G tail removal. This was completed for each sample.
```
fastp   --in1 Sample_A_R1.fastq.gz \
        --out1 Sample_A_R1.trimmed.fastq.gz \
        --in2 Sample_A_R2.fastq.gz \
        --out2 Sample_A_R2.trimmed.fastq.gz \
        --detect_adapter_for_pe \
        --thread 2 \
        --json 21_FP_OH_FSB_F_10.fastp.json \
        --html 21_FP_OH_FSB_F_10.fastp.html\
        -g 
```

Because 'MultiQC' rounds total read counts and does not display the exact total number of bases per sample, the following custom shell command to extract precise sequencing metrics.
```
for f in *.fastq.gz; do
  echo -ne "$f\t"
  zcat "$f" | awk 'NR%4==2{r++; b+=length($0)} END{printf "%d\t%d\t%.1f\n", r, b, b/r}'
done | column -t
```

This outputs the exact total read count, base count, and average read length for each individual sample file.
### Results

MultiQC report path: `/lustre/isaac24/proj/UTK0505/apenicks/test2/analyses/03_fastp/trimmed_data`

file name: trimmed_multiqc_report.html

For each sample, the read counts combine both the forward (R1) and reverse (R2) sequencing directions. These combined totals are then used alongside the reference genome size to calculate overall sequencing coverage.

| Sample | Reads before | Reads after | Mean length before | Mean length after |
| --- | --- | --- | --- | --- |
| A | 1,609,300| 1,609,300 | 150.0 | 150.0 |
| B | 321,860 | 321,860 | 150.0 | 150.0 |
| C | 1,609,300 | 1,593,279 | 150.0 | 125.9 |
| D | 1,609,300 | 1,609,300 | 150.0 | 150.0 |