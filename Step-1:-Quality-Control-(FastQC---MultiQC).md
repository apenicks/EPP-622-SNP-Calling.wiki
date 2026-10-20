## Step 1: Quality Control (FastQC + MultiQC)

### Commands

'FastQC' is a quality control tool that analyzes high-throughput sequencing data to assess sample quality, generating visual reports on base quality scores, adapter contamination, and GC content for individual samples.

Command to activate the Conda environment containing FastQC prior to executing quality analysis on the sample read sets.
```
conda activate snps
```

Create a directory to store the FastQC quality control reports.
```
mkdir 01_fastqc
```

Run 'FastQC' on each sample set within your target directory, specifying '-o .' (the -o flag followed by a space and a period) to output the resulting 'HTML' and zip files to the current directory.
```
fastqc ../../Raw_data/Sample_A_R1.fastq.gz -o . /
```

MultiQC gives a rounded number for total reads and does not report total bases per sample. To find out those numbers use this:

```
for f in *.fastq.gz; do
  echo -ne "$f\t"
  zcat "$f" | awk 'NR%4==2{r++; b+=length($0)} END{printf "%d\t%d\t%.1f\n", r, b, b/r}'
done | column -t
```

This gives the total reads, then the total bases, then the average read length for each file.

### Results

MultiQC report path: `/lustre/isaac24/proj/UTK0505/apenicks/test2/analyses/02_multiqc/\test2_multiqc.report.html`

MultiQC name: `test2_multiqc.report.html`

One sample has adapter and polyG issues, one sample has low quality, one sample has low coverage, and one is problem free. Label each sample below with its quality issues.
For each sample, report R1 + R2.

| Sample | Total reads | Total bases | Quality issues? |
| --- | --- | --- | --- |
| A | 1,609,300 | 241,395,000 | Problem Free |
| B | 321,860 | 48,279,000 | Low Coverage |
| C | 1609,300 | 241,395,000 | Adapter and polyG issues |
| D | 1,609,300 | 241,395,000 | Low Quality |