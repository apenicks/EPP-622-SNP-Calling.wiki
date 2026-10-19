Welcome to the EPP-622-SNP-Calling wiki!
# Lab Notebook Wiki — Template

**Instructions:** Copy each the template to your own github wiki. You are welcome to break into multiple pages if that makes it easier for you, just keep all the sections.

**Every command must be copy-pasteable and complete.** Not `ran fastp on the samples`. The actual command, with the actual arguments, in a formatted code block.

**Each command needs a comment.** What are you running and why? No need to be too long, but something like "Running FastQC to check the quality of the reads."

Your Name: Amanda

Server: sphinx

Repository URL: https://github.com/apenicks/EPP-622/edit/main/EPP622-2026-SNPCalling

## Setup

Create directory and symbolically link provided files.

```
cd /lustre/isaac24/proj/UTK0505/apenicks
mkdir test2
ln -s /lustre/isaac24/proj/UTK0505/test2/reads/*fastq.gz .
```