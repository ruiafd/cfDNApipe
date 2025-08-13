## cfDNApipe API Reference

This document describes the public APIs exposed by `cfDNApipe`, including configuration helpers, pipeline entrypoints, and step classes. Each section includes a brief description, parameters, and usage examples.

### Installation and Environment

- Install via conda using the provided environment file. See the project `README.md` for details.
- Import the package:
```python
from cfDNApipe import *
```

## Configuration

### pipeConfigure
Configure the environment for single-group analyses (WGS or WGBS) and ensure references exist. May download/build references automatically when requested.

Signature:
```python
pipeConfigure(threads=(cpu_count() / 2), genome=None, refdir=None, outdir=None, data=None, type=None, JavaMem=None, build=False)
```

Parameters:
- threads: int. Max threads to use.
- genome: str. 'hg19' or 'hg38'.
- refdir: str. Reference folder with genome and indexes.
- outdir: str. Root output folder. Subfolders will be created for intermediate, final and report results.
- data: str. 'WGBS' or 'WGS'.
- type: str. 'paired' or 'single'.
- JavaMem: str. Java memory per thread, e.g. '10G'.
- build: bool. If True, download/build references if missing.

Example:
```python
pipeConfigure(
    threads=32,
    genome="hg19",
    refdir="/data/ref/hg19_bowtie2",
    outdir="/data/out/WGS",
    data="WGS",
    type="paired",
    JavaMem="8G",
    build=True,
)
```

### pipeConfigure2 and switchConfigure
Configure the environment for case-control analyses. References are checked/built similarly to `pipeConfigure`. Use `switchConfigure` internally when running comparison pipelines to switch per-cohort output roots.

Signature:
```python
pipeConfigure2(threads=(cpu_count() / 2), genome=None, refdir=None, outdir=None, data=None, type=None, JavaMem=None, case=None, ctrl=None, build=False)
```

Parameters:
- threads, genome, refdir, outdir, data, type, JavaMem: same as `pipeConfigure`.
- case: str. Case cohort name (creates `outdir/<case>`).
- ctrl: str. Control cohort name (creates `outdir/<ctrl>`).
- build: bool. If True, prepare references if missing.

Example:
```python
pipeConfigure2(
    threads=48,
    genome="hg38",
    refdir="/ref/hg38_bismark",
    outdir="/work/WGBS_case_control",
    data="WGBS",
    type="paired",
    case="HCC",
    ctrl="CTRL",
    JavaMem="10G",
    build=True,
)
```

`switchConfigure(confName)` is used internally by pipelines to switch between case and control sub-configurations.

## Pipeline Entrypoints

High-level convenience functions that orchestrate complete analyses.

### cfDNAWGS
Process WGS data (paired or single). Performs FastQC, adapter identification/removal (optional), mapping (Bowtie2), sorting, duplicate removal (optional), QC (Qualimap), optional CNV/arm-level CNV/fragmentation profile, and optional report.

Signature excerpt (see source for full defaults):
```python
def cfDNAWGS(inputFolder=None, fastq1=None, fastq2=None,
             adapter1=[...], adapter2=[...], fastqcOP=None,
             idAdapter=True, idAdOP=None,
             rmAdapter=True, rmAdOP={"--qualitybase": 33, "--gzip": True},
             bowtie2OP={"-q": True, "-N": 1, "--time": True},
             dudup=True, CNV=False, armCNV=False, fragProfile=False,
             report=False, verbose=False, box=True):
```

Example:
```python
pipeConfigure(..., data="WGS", type="paired", build=True)
res = cfDNAWGS(
    inputFolder="/fastq/case1",
    rmAdapter=True,
    CNV=True,
    armCNV=True,
    fragProfile=True,
    report=True,
    verbose=False,
)
# Access outputs as attributes if box=True
print(res.bamsort.bamOutput)
```

### cfDNAWGBS
Process WGBS data (paired or single). Uses Bismark for mapping, optional duplicate removal, methylation extraction, and optional CNV/fragmentation profile/deconvolution/report.

Signature excerpt:
```python
def cfDNAWGBS(inputFolder=None, fastq1=None, fastq2=None,
              adapter1=[...], adapter2=[...], fastqcOP=None,
              idAdapter=True, idAdOP=None,
              rmAdapter=True, rmAdOP={"--qualitybase": 33, "--gzip": True},
              bismarkOP={"-q": True, "--phred33-quals": True, "--bowtie2": True, "--un": True},
              dudup=True, dudupOP=None,
              extractMethyOP={"--no_overlap": True, "--report": True, "--no_header": True, "--gzip": True, "--bedGraph": True, "--zero_based": True},
              methyRegion=None, armCNV=False, CNV=False, fragProfile=False,
              deconvolution=False, report=False, verbose=False, box=True):
```

Example:
```python
pipeConfigure(..., data="WGBS", type="paired", build=True)
res = cfDNAWGBS(
    inputFolder="/fastq/sampleA",
    rmAdapter=True,
    dudup=True,
    deconvolution=True,
    report=True,
)
```

### cfDNAWGS2
Case/control WGS analysis, running `cfDNAWGS` separately for case and control, then performing between-group comparisons (fragmentation profile, OCF, CNV as requested) and generating an optional comparative report.

Signature excerpt:
```python
def cfDNAWGS2(caseFolder=None, ctrlFolder=None,
              caseName=None, ctrlName=None,
              caseFq1=None, caseFq2=None, ctrlFq1=None, ctrlFq2=None,
              caseAdapter1=[...], caseAdapter2=[...],
              ctrlAdapter1=[...], ctrlAdapter2=[...],
              fastqcOP=None, idAdapter=True, idAdOP=None,
              rmAdapter=True, rmAdOP={...}, bowtie2OP={...},
              dudup=True, CNV=False, armCNV=False, fragProfile=False,
              OCF=False, report=False, verbose=False, box=True):
```

Example:
```python
pipeConfigure2(..., data="WGS", type="paired", case="HCC", ctrl="CTRL", build=True)
case_out, ctrl_out = cfDNAWGS2(
    caseFolder="/fastq/HCC",
    ctrlFolder="/fastq/CTRL",
    caseName="HCC",
    ctrlName="CTRL",
    CNV=True,
    armCNV=True,
    fragProfile=True,
    OCF=True,
    report=True,
)
```

### cfDNAWGBS2
Case/control WGBS analysis analogous to `cfDNAWGS2`, with Bismark and methylation extraction.

Signature excerpt:
```python
def cfDNAWGBS2(caseFolder=None, ctrlFolder=None,
               caseName=None, ctrlName=None,
               caseFq1=None, caseFq2=None, ctrlFq1=None, ctrlFq2=None,
               caseAdapter1=[...], caseAdapter2=[...],
               ctrlAdapter1=[...], ctrlAdapter2=[...],
               fastqcOP=None, idAdapter=True, idAdOP=None,
               rmAdapter=True, rmAdOP={...}, bismarkOP={...}, dudup=True,
               dudupOP=None, extractMethyOP={...}, methyRegion=None,
               armCNV=False, CNV=False, fragProfile=False, deconvolution=False,
               OCF=False, report=False, verbose=False, box=True):
```

Example:
```python
pipeConfigure2(..., data="WGBS", type="paired", case="HCC", ctrl="CTRL", build=True)
case_out, ctrl_out = cfDNAWGBS2(
    caseFolder="/fastq/HCC",
    ctrlFolder="/fastq/CTRL",
    caseName="HCC",
    ctrlName="CTRL",
    deconvolution=True,
    report=True,
)
```

## Step Classes

All step classes inherit from an internal `StepBase` that manages inputs, outputs, parameters, logging, and idempotent execution. Step constructors run the action immediately; their public attributes include `inputs`, `outputs`, and `params` dictionaries, plus convenience getters like `getOutput(...)`.

Unless otherwise specified, a step either accepts raw inputs (when `upstream is None or True`) or consumes outputs from a compatible upstream step instance.

Below are commonly used steps with purpose, key parameters, and minimal examples.

### Input Preparation

#### inputprocess
- Purpose: Auto-arrange FASTQ inputs from explicit lists or a folder; used at the start of pipelines.
- Upstream: None
- Key params: `fqInput1`, `fqInput2`, `inputFolder`

Example:
```python
pipeConfigure(...)
init = inputprocess(inputFolder="/fastq")
print(init.getOutput("fq1"))  # list of R1 files
print(init.getOutput("fq2"))  # list of R2 files (paired)
```

### QC and Adapter Handling

#### fastqc
- Purpose: Run FASTQC on FASTQ files.
- Upstream: `inputprocess` (or raw FASTQs)
- Key params: `fastqInput`, `fastqcOutputDir`, `threads`, `other_params`

Example:
```python
fq = fastqc(upstream=init, other_params={"--nogroup": True})
```

#### identifyAdapter
- Purpose: Detect adapters in paired-end data using AdapterRemoval.
- Upstream: `inputprocess`
- Key params: `fqInput1`, `fqInput2`, `other_params`

Example:
```python
ad = identifyAdapter(upstream=init)
```

#### adapterremoval
- Purpose: Trim adapters using AdapterRemoval.
- Upstream: `inputprocess` or `identifyAdapter`
- Key params: `adapter1`, `adapter2`, `threads`, `other_params`

Example:
```python
trim = adapterremoval(upstream=ad, other_params={"--qualitybase": 33, "--gzip": True})
```

### Alignment

#### bowtie2
- Purpose: Map WGS reads with Bowtie2 and produce BAM.
- Upstream: `inputprocess` or `adapterremoval`
- Key params: `ref`, `threads`, `paired`, `other_params`

Example (uses configured reference when chained):
```python
aln = bowtie2(upstream=trim, other_params={"-N": 1, "--time": True})
```

#### bismark
- Purpose: Map WGBS reads with Bismark.
- Upstream: `inputprocess` or `adapterremoval`
- Key params: `ref`, `threads`, `paired`, `other_params`

Example:
```python
bs = bismark(upstream=trim, other_params={"--bowtie2": True, "--un": True})
```

### BAM Processing and QC

#### bamsort
- Purpose: Sort and index BAMs using samtools.
- Upstream: `bowtie2`, `bismark`, or `bismark_deduplicate`
- Key params: `threads`

```python
sorted_bam = bamsort(upstream=aln)
```

#### rmduplicate
- Purpose: Remove duplicates using GATK MarkDuplicates.
- Upstream: `bamsort`
- Key params: `Xmx`, `threads`

```python
dedup = rmduplicate(upstream=sorted_bam, Xmx="6G")
```

#### qualimap
- Purpose: Generate alignment QC (coverage, depth, mapping stats) with Qualimap.
- Upstream: `bamsort`, `rmduplicate`, `addRG`, or `BQSR`
- Key params: `memSize`, `threads`, `other_params`

```python
qc = qualimap(upstream=sorted_bam, memSize="8G")
```

### BED Conversion and Fragment Length

#### bam2bed
- Purpose: Convert BAM to BED/BED.GZ (+ index). Supports length filtering for paired-end data.
- Upstream: `bamsort` or `rmduplicate`
- Key params: `paired`, `fragFilter`, `minLen`, `maxLen`

```python
beds = bam2bed(upstream=dedup, fragFilter=False)
```

#### fraglenplot
- Purpose: Plot per-sample fragment length distributions and a multi-sample summary.
- Upstream: `bam2bed`
- Key params: `maxLimit`, `ratio1`, `ratio2`

```python
fl = fraglenplot(upstream=beds, maxLimit=500)
```

### CNV (single cohort)

#### cnvbatch
- Purpose: Run CNVkit batch to compute CNV per sample (with or without controls for reference building).
- Upstream: `bamsort` or `rmduplicate`
- Key params: `access`, `annotate`, `reference_cnn`, `other_params`, `threads`

```python
cnv_b = cnvbatch(caseupstream=dedup, access=Configure.getConfig("access-mappable"), annotate=Configure.getConfig("refFlat"))
```

#### cnvPlot
- Purpose: Generate diagram and scatter plots from CNVkit outputs.
- Upstream: `cnvbatch`
- Key params: `diagram`, `diagram_params`, `scatter`, `scatter_params`

```python
cnv_fig = cnvPlot(upstream=cnv_b)
```

#### cnvTable
- Purpose: Compute breaks and gene metrics from CNVkit outputs and export tables.
- Upstream: `cnvbatch`
- Key params: `breaks`, `breaks_params`, `genemetrics`, `genemetrics_params`

```python
cnv_tbl = cnvTable(upstream=cnv_b)
```

#### cnvHeatmap
- Purpose: Draw a heatmap across multiple samples from CNVkit CNR files (optionally ordered).
- Upstream: `cnvbatch`

```python
cnv_heat = cnvHeatmap(upstream=cnv_b)
```

### Fragmentation profile and GC correction (case-control workflows)

#### fpCounter
- Purpose: Count short and long fragments per bin (fragmentation profile) or read counts for CNV mode.
- Upstream: `bam2bed`
- Key params: `processtype` (1=fragmentation profile, 2=CNV), `domains`, `binlen`

```python
fp = fpCounter(upstream=beds, processtype=1)
```

#### runCounter
- Purpose: Generate GC (.gc.wig) or read (.read.wig) wig files from FASTA or BAM.
- Upstream: None or `bamsort`/`rmduplicate`
- Key params: `filetype` (0=gc from FASTA, 1=read from BAM), `binlen`

```python
# GC wig from configured genome FASTA
wig_gc = runCounter(filetype=0)
```

#### GCCorrect
- Purpose: Apply GC correction to read counts or fragmentation counts.
- Upstream: `runCounter` for gcwig; and `runCounter`/`fpCounter`/`bamCounter` for read counts
- Key params: `readtype` (1=wig, 2=txt/csv), `corrkey` ('/' or '-')

```python
gc_corr = GCCorrect(readupstream=fp, gcupstream=wig_gc, readtype=2, corrkey='-')
```

#### fragprofplot
- Purpose: Plot fragmentation profiles per chromosome, given case/control short/long counts.
- Upstream: `fpCounter` or `GCCorrect`

```python
fp_plot = fragprofplot(caseupstream=fp, ctrlupstream=fp, labelInput=["HCC","CTRL"])
```

### OCF (Open Chromatin Fragmentation)

#### computeOCF
- Purpose: Compute OCF metrics relative to a reference region set.
- Upstream: `bam2bed` for case and control
- Key params: `refRegInput` (defaults to configured OCF reference)

```python
ocf = computeOCF(caseupstream=beds, ctrlupstream=beds)
```

#### OCFplot
- Purpose: Boxplot visualization of OCF metrics across tissues.
- Upstream: `computeOCF`

```python
ocf_fig = OCFplot(upstream=ocf, labelInput=["HCC","CTRL"])
```

### Arm-level CNV z-scores (case-control)

#### computeCNV
- Purpose: Compute z-scores per chromosome arm and plot a heatmap between case and control groups.
- Upstream: `GCCorrect` (for case and control)
- Key params: `cytoBandInput` (defaults to configured cytoBand)

```python
z = computeCNV(caseupstream=gc_corr, ctrlupstream=gc_corr)
```

## Notes and Conventions

- All paths are resolved to absolute paths internally.
- Most steps accept `upstream` to chain processing; when `upstream` is provided, many parameters default from `Configure`/`Configure2` and upstream outputs.
- When `verbose=False` (recommended for performance), tasks run with reduced console output and may parallelize internally.
- Many steps write logs and records under their step folder (e.g., `step_01_fastqc`) when part of a pipeline.
- Pipeline entrypoints return a `Box` object (when `box=True`) so results can be accessed via dot notation.

## Complete List of Exported Components

The package exposes the following commonly used components via `from cfDNApipe import *`:

- Configuration: `Configure`, `pipeConfigure`, `Configure2`, `pipeConfigure2`, `switchConfigure`
- Pipelines: `cfDNAWGS`, `cfDNAWGBS`, `cfDNAWGS2`, `cfDNAWGBS2`
- Input/QC/Adapters: `inputprocess`, `fastqc`, `identifyAdapter`, `adapterremoval`
- Aligners: `bowtie2`, `bismark`
- BAM processing/QC: `bamsort`, `rmduplicate`, `qualimap`
- BED/Fragments: `bam2bed`, `fraglenplot`, `fraglenplot_comp`
- CNV (CNVkit): `cnvbatch`, `cnvPlot`, `cnvTable`, `cnvHeatmap`
- Fragmentation profile: `fpCounter`, `fragprofplot`
- Counters/GC correction: `runCounter`, `GCCorrect`
- OCF: `computeOCF`, `OCFplot`
- Arm-level CNV: `computeCNV`
- Reports: `report_generator`, `report_generator_comp`

For detailed parameter defaults and behaviors, consult the docstrings in the corresponding modules under `cfDNApipe/` and the project `README.md`.