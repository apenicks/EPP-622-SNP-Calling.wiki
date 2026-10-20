## Assignment Analysis - Questions to answer

**Q1.) How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?**
Across the sample set, profiles varied: Sample A served as a problem-free baseline, Sample B suffered from low coverage, Sample C exhibited low quality with reduced post-trimming read lengths, and Sample D contained adapter and polyG contamination. These metrics are critical for downstream SNP calling because adequate read count provides the statistical depth required to reliably distinguish true variants from background noise, while high read quality ensures base-call accuracy to prevent sequencing errors from being miscalled as false-positive polymorphisms.

**Q2.) What are the relative merits and drawbacks of filtering? Interpret the above chart in terms of the original quality issues, and how those yielded different outcomes. When is filtering a good idea vs when it is it a bad idea? Think specifically about false positives vs false negatives.**
Filtering sequencing reads removes adapter artifacts, homopolymer tails, and low-quality bases, preventing false positives during variant calling. However, its drawback is the risk of over-filtering, which discards valid reads, reduces coverage depth, and inflates false negatives.   
In the results table, the raw datasets maintain strong sensitivity (high TPs around 4,855–4,875 and low FPs), though Sample B inherently suffers higher initial false negatives (578) due to its low coverage. Applying gentle or strict filtering drastically alters outcomes: gentle filtering causes massive false-positive spikes (up to 4,865 FPs), while strict filtering sharply truncates true calls and elevates false negatives up to 4,772, demonstrating how miscalibrated thresholds distort accuracy.   
Filtering is a good idea when targeted at specific platform errors, such as removing polyG tails or adapters in Sample D to prevent miscalled variants. It is a bad idea when applied blindly or over-aggressively—especially on low-coverage samples like Sample B—where trimming marginal reads destroys the necessary statistical support for true alleles, directly driving up false negatives. 

**Q3.) Pick **two false negatives** and **two false positives**, from any sample. For each, tell me the sample, tell me the chromosome and coordinate location, put in a screenshot of IGV or JBrowse, and explain the specific cause of the FN or FP call.**

I chose Stringent Filtered Sample A and B for the false negative representation and Raw Sample D and Gentle Filtered Sample D. I reviewed the sample data in the eval_out files and used 'head Sample_A_R_stringent_false_negatives.tsv' and 'head Sample_B_R_stringent_false_negatives.tsv' in the Stringent_eval_out output directory. Then used 'head Sample_D_R_raw_false_positives.tsv' in the raw_eval_out directory and 'head Sample_D_R_gentle_false_positives.tsv' in the gentle_eval_out output directory. 

Stringent Sample A 
Chromosome: NC_001133.9 Position: 160,949 (FN)

In Stringent Sample A at position NC_001133.9:160,949, this false negative likely occurred because the stringent filter's strict cutoffs discarded a true mutation that failed to meet its elevated quality thresholds. When inspecting the read alignment in JBrowse at this coordinate, the true variant was likely dropped due to localized low read depth, lower mapping quality scores, or reads where the variant base appeared near read ends.

<img width="795" height="57" alt="image" src="https://github.com/user-attachments/assets/f05c9f24-83ec-4b15-9ee7-7933f58fe177" />


<img width="1226" height="720" alt="image" src="https://github.com/user-attachments/assets/4b4b833a-86fb-47c2-ae91-bb2318bcf50a" />


Stringent Sample B 
Chromosome: NC_001133.9 Position: 8,027 (FN)

The false negative is a consequence of over-filtering: a true variant was discarded because it narrowly missed the stringent tier's strict coverage, base quality, or mapping quality requirements.

<img width="795" height="57" alt="image" src="https://github.com/user-attachments/assets/b2d8e669-8619-4adc-8c92-3a519df4244d" />


<img width="1226" height="722" alt="image" src="https://github.com/user-attachments/assets/3d3ed726-a2bd-41f8-8b2e-9d57ef4c286f" />


Raw Sample D
Chromosome: NC_001136.10 Position: 13,644 (FP)

The false positive likely occurred because the filtering parameters were non-existent (in the raw set) to strip away technical or background errors allowing for misalignments or low-quality base mismatches to be mistaken and flagged as true variants. 

<img width="564" height="49" alt="image" src="https://github.com/user-attachments/assets/9ba89c0f-6df0-41af-b1d4-85d7e37905ed" />


<img width="1006" height="552" alt="image" src="https://github.com/user-attachments/assets/24e2e1c3-10cf-457f-ade4-c4949e54f43c" />

Gentle Filter Sample D
Chromosome: NC_001137.3 Position: 91920 (FP)

The false positive likely occurred because the filtering parameters were too lenient in the gentle set to fully strip away background errors, allowing minor misalignments or low-quality base mismatches to slip through and be incorrectly flagged as true variants.

<img width="596" height="45" alt="image" src="https://github.com/user-attachments/assets/93e5f6df-c626-4224-865a-363b70b021e1" />


<img width="1164" height="686" alt="image" src="https://github.com/user-attachments/assets/c402daf0-6c24-4ff6-a643-57a9666d0e8e" />


## AI Analysis - Pipeline Audit

Model used: Gemini

Date generated: 09/16/2026

My AI prompt: How to write you a complete short-read SNP calling pipeline for a haploid fungal genome, starting from paired FASTQ and ending at a filtered VCF. 

**Q4.)Three things it got right.**
The AI-generated script correctly identified essential core steps: trimming adapters with `fastp`, indexing reference sequences prior to alignment, and applying quality and depth thresholds to remove false-positive variant calls. However, it used GATK `HaplotypeCaller` and standard `bwa` rather than the `bcftools mpileup` workflow and `bwa-mem2` specified in your class protocol, and it completely omitted the ground-truth benchmark evaluation step (`evaluate_snps_v4.py`). Hands-on testing is required to catch tool mismatches, adjust filter thresholds for low coverage, and fix syntax errors that could impact script execution. 

**Q5.) Three things you don't understand and would want to learn more about before using. Or do you understand all of it? If so be ready to answer questions about it.**
I would like to deepen my understanding of SAM and BAM files and how to generate them using tools like bwa-mem2 and samtools. Additionally, I want to gain more experience with understanding of how to read and interpret MultiQC reports to effectively evaluate read quality, trimming results, and alignment performance across my pipeline. Finally, I would like to get more experience with bcftools filtering options, including how to set appropriate quality thresholds and construct precise expressions to isolate high-confidence variants.

**Q6.) How specifically would you assess the results of this pipeline for accuracy?**
Assessing the accuracy of a SNP calling pipeline comes down to three basic checks. First, you compare the called variants against a known truth set or answer key using an evaluation script to measure precision and recall. Second, check the summary stats from the VCF file since haploids have one set of chromosomes, a real mutation should have nearly 100% read support instead of a 50/50 split, and overall DNA changes should hit a 2.0 ratio. Third, visually inspect variants in a genome browser like IGV to confirm that the sequencing reads line up cleanly across the site without clustering errors near the ends of reads.

**Q7.) What did the labs teach you that turned out to matter for evaluating the AI-generated code?**
The labs gave me hands-on practice building shell scripts, interpretation of MultiQC reports, and using tools for trimming, filterning, and variant calling which aids with detecting errors in AI-generated code. Most importantly, evaluating true metrics.

**Q8.) What is the value of learning about a computational genomics task before using AI for it — or is there none?**
While AI can quickly generate functional code, it frequently introduces biological mistakes. Understanding file mechanics, MultiQC diagnostics, and evaluation metrics like precision and recall ensures I can write precise prompts, audit AI-generated code for silent failures, and independently verify that my pipeline produces scientifically accurate results.
