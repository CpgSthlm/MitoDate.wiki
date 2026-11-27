# Requirements

## Input Data

MitoDate accepts multiple sequence alignments in FASTA format.
Metadata and prior information are provided in separate files.
Compressed files (gzip or bzip2) are supported and will be
automatically uncompressed.

## Computational Requirements

Computational requirements depend on dataset size (number of
sequences), alignment length, and MCMC chain length. Small
datasets (e.g., 10-20 sequences with 10-20 kb alignments) can
be processed on a single machine with 8 cores and 16 GB
memory in a few hours. Larger datasets require more
computational resources and benefit significantly from
multi-threading and hardware acceleration (BEAGLE library).

Nextflow and a container engine must be available in your
environment, see [Set Up Your Working Environment](3-How-to-Run-MitoDate#1-set-up-your-working-environment).

Ensure sufficient storage space, as the pipeline generates
many large intermediate files in the `work` directory.
Temporary files can be deleted after successful completion,
see [Data Cleanup](4-Data-Cleanup).


# Configuration

## Sample Metadata

The sample metadata file is a TSV (tab-separated values) file
that provides information about each sample to be analyzed.
A template is available at `assets/template_meta.tsv`.

The metadata file must contain the following columns:

- **`Sample_ID`**: A unique identifier for each sample. This must match the corresponding sequence identifier in the MSA exactly.

- **`Species`**: The species name associated with each sample. Scientific names, common names, or abbreviated names can be used. This column is primarily intended for dataset documentation and does not directly affect the molecular dating analysis.

- **`Origin`**: The geographic origin of each sample (optional). This column is used for documentation and does not directly influence the molecular dating analysis.

- **`Group-By`**: Defines how samples are grouped for downstream analyses, including estimation of the time to the most recent common ancestor (TMRCA).

- **`Calibrated_yBP`**: The sample age in calibrated years before present (cal yBP). Use `0` for modern samples and `ND` for undated samples. This column accepts numeric ages or `ND` only.

- **`TipDating`**: Specifies whether a sample should be included in the tip-dating procedure. Use `Y` for samples to be dated and `N` for samples that should not be tip-dated.

Example format:
```
Sample_ID	Species	Origin	Group-By	Calibrated_yBP	TipDating
Sample1	M.primigenius	WEU	Clade1	10000	N
Sample2	M.primigenius	NNA	Clade2	ND	Y
Sample3	M.primigenius	MEU	Clade3	ND	Y
```


## FASTA Sequences

A multiple sequence alignment in FASTA format with all
sequences aligned to the same length. Valid characters are
A, T, G, C, N and IUPAC degenerate DNA codes. Sequences must
have simple headers (e.g., `>Sample_ID`) and the header must
correspond exactly to the sample ID in the metadata.
Ideally the MSA must be curated prior to running the pipeline.
As a minimum, we suggest removing any sites that are represented
only by one sample (and gaps in the rest) and removing any
problematic regions within the hypervariable region in the D-Loop

## Priors File

A CSV (comma-separated values) file specifying the prior distributions used for tip dating individual samples.
A template is available at `assets/template_priors.csv`.

Column descriptions:

- **`taxa`**: The sample identifier, which must match the `Sample_ID` in the metadata file.

- **`date`**: An approximate initial age (in years before present) used to initialize the Bayesian analysis. A reasonable estimate is sufficient, as this value is not the final inferred age.

- **`prior`**: The prior distribution assigned to the sample. Supported values are `uniform`, `normal`, and `lognormal`.

- **`param1`**: The first parameter of the prior distribution. For uniform priors, this is the lower bound. For normal and lognormal priors, this represents the mean parameter.

- **`param2`**: The second parameter of the prior distribution. For uniform priors, this is the upper bound. For normal and lognormal priors, this represents the standard deviation parameter.

- **`offset`**: An offset applied to the selected prior distribution. The default value is `0`.


Example format:
```
taxa,date,prior,param1,param2,offset
Sample2,40000,uniform,1000,1000000,0
Sample3,45000,normal,100000,10000,0
Sample4,45000,lognormal,500000,50000,0
```

> **Note:** Taxa names must exactly match the `Sample_ID` in the metadata file and the sequence headers in the FASTA alignment.

> **Note:** Tip-dating priors are the initial assumptions of molecular ages,
> or time constraints, applied to the tips of the phylogeny. They play a
> crucial role in the analysis by incorporating existing knowledge and
> uncertainty into the Bayesian inference. Such priors can be derived from
> archaeological, geographical, or stratigraphic context.


## Configuration File

The configuration file is a text file in Groovy format that
contains pipeline workflow steps and analysis parameters. A
template configuration file is available at `assets/custom.config`.
It is recommended to make a copy and modify it according to
your needs.

Detailed instructions and descriptions of the available parameters 
are provided as comments within the configuration file.

Start by setting `run_mode` to one of `tip_dating`, `rerun_samples`,
or `joint_tree`. The remaining required fields depend on the selected
mode.

See [How to Run MitoDate](3-How-to-Run-MitoDate) for detailed parameter descriptions
and use cases.

## Error Strategy

Set `process_errorStrategy` in `custom.config` to control how Nextflow reacts when a process fails.

- `ignore`: keep running and continue with remaining tasks.
- `terminate`: stop the workflow immediately on first failure.
- `finish` (default): stop scheduling new tasks, but let running tasks complete.
- `retry`: retry failed tasks (up to process/profile retry limits).

## Compute Resources Configuration

Configuration files specifying compute resources for MitoDate
processes are located in the `configs/` directory. Different
profiles are provided for various compute environments:

- `configs/dardel.config` - For the Dardel HPC cluster (PDC)
- `configs/dardel_test.config` - Test configuration for the Dardel cluster
- `configs/mjolnir.config` - For the Mjolnir HPC cluster
- `configs/mjolnir_test.config` - Test configuration for the Mjolnir cluster
- `configs/modules.config` - Module-level configuration
- `configs/nf-core-label.config` - nf-core standard resource labels

The `mjolnir` profile, for example, loads the corresponding `configs/mjolnir.config` file and specifies the cluster's SLURM and Singularity settings, where the user define how much computation source allocated to each job.

If you are using one of the supported HPC systems, simply select the appropriate profile when launching the pipeline.

You can adjust the resources allocated to each process in
these configuration files. If a process fails due to
insufficient memory or time, update the relevant
configuration to allocate more resources.

If you are running on another HPC system, you may need to create a custom execution profile with the appropriate scheduler, resources, and container settings.
To create a profile for your HPC system, copy `configs/dardel.config`
and modify it with your HPC's CPU, memory, time, and partition settings:

```groovy
process {
    executor = 'slurm'
    cpus = 16
    memory = '64 GB'
    time = '48h'
    queue = 'your_partition_name'
}
```

To add a new compute resource configuration file, place it in
the `configs/` directory and include it in the configuration:

```
includeConfig 'configs/my_compute_environment.config'
```

Then run with your profile:

```bash
nextflow run main.nf -c custom.config -profile your_hpc
```
