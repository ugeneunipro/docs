---
title: "Gene-by-gene Approach for Characterization of Genomes"
weight: 400
---

# Gene-by-gene Approach for Characterization of Genomes

Suppose you have genomes and you want to characterize them. One of the ways to do that is to build a table detailing which genes are present in each genome and which are not.

## Step-by-step Instructions

1. Create a local BLAST database of your genome sequence/contigs. One database per genome.
2. Create a file with sequences of the genes you want to explore. This file will serve as the input file for the workflow.
3. Set up the location and name of the BLAST database you created for the first genome.
4. Set up output files: report location and (optionally) a file with annotated (via BLAST) sequences. You can delete the **Write Sequence** element if output sequences are not needed.
5. Run the workflow.
6. Run the workflow again on the same input and output files, changing only the BLAST database for each genome you have.

As a result, you'll get a report file with “Yes” and “No” values:

- “Yes” means the gene is found in the genome.
- “No” might mean the gene is missing, but it's recommended to analyze all the “No” cases using the annotated files. Just open the file and find the sequence by gene name.

---

## How to Use This Sample

If you haven't used workflow samples in UGENE before, refer to [How to Use Sample Workflows](../../introduction/how-to-use-sample-workflows).

---

## Workflow Sample Location

The workflow sample **Gene-by-gene Approach for Characterization of Genomes** is in the **Scenarios** section of the Workflow Designer samples.

---

## Workflow Image

The workflow looks as follows:

![Workflow image](/images/65930545/65930546.png)

---

## Workflow Wizard

The wizard has four pages. The last two configure separate output files for the annotated sequences and the gene-by-gene report.

### 1. Input sequence(s)

Add the file containing the gene sequences to the input dataset, then click **Next**.

![Input sequence(s) page with the controls for adding files to a dataset](/images/65930545/65930547.png)

---

### 2. BLAST search

Select the local database to search. Expand **Additional** and scroll down to see **Culling limit** and the other advanced settings.

![BLAST search page with Additional expanded to show Culling limit, Temporary folder, Gap costs, and Match scores](/images/65930545/65930548.png)

| Parameter | Description |
|-----------|-------------|
| **Search type** | Type of BLAST search. |
| **Database Path** | Folder containing the BLAST database files. |
| **Database Name** | Base name of the database files. |
| **Expected value** | E-value threshold for reporting matches. |
| **Annotate as** | Name assigned to result annotations. Use this same name on the report page. |
| **Gapped alignment** | Whether to allow gaps in the alignment. |
| **Tool Path** | Path to the BLAST executable. |
| **BLAST output** | Path to the BLAST result file. |
| **BLAST output type** | Format of the BLAST result file. |
| **Culling limit** | Discard a hit if its query range is contained within at least this many higher-scoring hits. The default, `0`, disables culling. |
| **Temporary folder** | Folder for temporary BLAST files. |
| **Gap costs** | Costs for opening and extending a gap. |
| **Match scores** | Reward for a match and penalty for a mismatch. |

---

### 3. Write sequence

By default, the workflow writes the annotated sequences to `annotated_sequence.gb` in **GenBank** format. Click **Next** after setting the sequence output options.

![Write sequence page with the GenBank output file and sequence-writing options](/images/65930545/65930549.png)

| Parameter | Description |
|-----------|-------------|
| **Output file** | Where to save the sequences. |
| **Output file suffix** | Suffix to add when the workflow generates a file name. |
| **Document format** | File format for the sequences. The default, GenBank, preserves annotations. |
| **Existing file** | What to do if the output file already exists. The default is **Rename**. |
| **Accumulate objects** | Choose **True** to write incoming sequences to one file or **False** to write separate files. |
| **Split sequence** | Number of parts to split each sequence into. This option appears when the document format is **FASTA**. |

---

### 4. Gene-by-gene approach report

Choose where to write the report and which annotations it should use. When finished, click **Apply** to keep the settings in Workflow Designer or **Run** to start the workflow.

![Gene-by-gene approach report page showing the report file, merge mode, annotation name, and identity cutoff](/images/65930545/gene-by-gene-report.png)

| Parameter | Description |
|-----------|-------------|
| **Output file** | Where to save the report. The default is `report.txt`. |
| **Existing file** | Choose **Merge** (the default) to combine results with an existing report, **Overwrite** to replace it, or **Rename** to keep the old file separately. |
| **Annotation name** | Name of the annotations to include. It must match **Annotate as** on the BLAST search page. Both default to `blast_result`. |
| **Identity cutoff** | Minimum percentage required for the hit length relative to the input sequence length and for BLAST identity when available. The default is 90%. |
