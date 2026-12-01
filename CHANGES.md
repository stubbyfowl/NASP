# Changes on `fix/modernize-deps`

Small fixes that let NASP run on current Python and current samtools. No change to
NASP's results, no Go changes, no version bump. Background: the 2026 diagnosis
of the broken bioconda package (FINDINGS.md, kept outside this repo).

## 1. `pkg_resources` → `importlib.resources`

setuptools removed `pkg_resources` in 82.0.0. NASP used it to find files shipped inside the
package, so on a current environment these crash with
`ModuleNotFoundError: No module named 'pkg_resources'`:

- `nasp matrix` / `export` / `duplicates` / `frankenfasta`, and the matrix step of every run
  (`nasp/nasp.py`, `gonasp_path`)
- the default adapter file offered when Trimmomatic is enabled (`nasp/nasp.py`,
  `_get_trimming_parameters`)
- external-genome import (`nasp/convert_external_genome.py`)

All four call sites now use `importlib.resources.files()` from the standard library. That
needs Python 3.9+, so `setup.py` now declares `python_requires='>=3.9'`.

## 2. `samtools sort` syntax

Every aligner pipes its output through `samtools sort - <prefix>`. samtools 1.3 removed that
form, which is why NASP has been stuck on samtools 1.2 or older. The four call sites in
`nasp/dispatcher.py` now emit:

    samtools sort -T <prefix> -o <prefix>.bam -

The `-T` matters. Without it, samtools 1.1 writes no BAM and still exits 0. With it, the same
command works on samtools 1.1, 1.9 and 1.24.

## 3. Raw strings for regex literals

Eight regex patterns used escapes like `\.` and `\d` in plain strings. That gives a
`SyntaxWarning` on Python 3.12+ and will become an error in a future Python. They are now
`r'...'` strings. Each pattern was checked to be byte-for-byte identical before and after.

## 4. SAMtools/BCFtools SNP caller retired

This caller runs `samtools mpileup -uD | bcftools view -ceg`, which is samtools/bcftools 0.1.x
syntax. Every bcftools on bioconda rejects it (`Could not parse --min-ac eg`), so it could only
produce empty VCFs. It's now retired the same way SolSNP was:
- it's no longer offered in the interactive prompts, which now list GATK and VarScan;
- a config file that still names it is skipped with a clear message.

`_run_samtools` is left in place for anyone who later ports it to `bcftools call`.

## 5. `"rU"` / `"U"` file modes in helper scripts

Python 3.11 removed the `"U"` (universal newlines) file mode, so `open(path, "rU")` now raises
`ValueError: invalid mode`. Text mode has handled every newline style since Python 3.0, so all 16
occurrences in `scripts/filter_matrix_by_distance.py`, `filter_matrix_by_genome.py`,
`nasp_to_plink.py` and `annotate_NASP.py` now use `"r"`. Bioconda PR #71307 found this first and
fixed the first two scripts; this branch covers all four.

## 6. Valid VCF from `nasp export --type vcf`

The Go VCF writer produced files that VCF readers reject or misread:
- `##fileFormat` instead of `##fileformat`
- a malformed contig line, with the wrong length
- **INFO and FORMAT columns swapped on every record**
- undeclared `AN`/`FT` fields
- genotype numbers taken from the pattern digit

The fix is the `vcf-export.patch` from bioconda PR #71307 (by PovilasMat), applied unchanged. The
FASTA export is unaffected.

## How it was tested

- **Full pipeline on `examples/example_1`** (BWA-mem + GATK 3.8 UnifiedGenotyper + external
  genome + duplicate check, Linux x86_64, Python 3.12). Three runs:
  - original code + samtools 1.1
  - this branch + samtools 1.1
  - this branch + samtools 1.24, started with `--config`

  All three gave byte-identical `master.tsv`, `bestsnp.tsv` and `missingdata.tsv`, and all three
  match `examples/example_1_output_files/` exactly (3,977 positions, the same 5 SNPs). The
  fixes change no results, and this branch works on current samtools.
- **Install and entry points** on Python 3.9, 3.10, 3.13 and 3.14, in environments with no
  `pkg_resources`. All five console scripts work, `nasp matrix` and `nasp export` reach the Go
  binary, and the bundled adapter FASTA is found.
- **`compileall` with `-W error::SyntaxWarning`** is clean on the same versions.
- **Helper scripts:** on Python 3.14, `filter_matrix_by_genome.py` failed with
  `ValueError: invalid mode: 'rU'` before §5. After it, the script correctly removes a genome column
  from `examples/example_1_output_files/bestsnp.tsv`.
- **VCF export:** exporting the example `bestsnp.tsv` and checking the VCF structure (line 1,
  contig lines, column counts, declared INFO/FORMAT keys, genotype values) finds 13 problems before
  §6 and none after. The FASTA export is byte-identical before and after.
- **Not re-run after §4–§6:** the full example_1 pipeline run predates them. §5 and §6 touch only
  the helper scripts and the VCF exporter, which that run's `.tsv` comparison doesn't cover.

## Not changed (deliberately)

- **Go code, apart from the VCF exporter (§6).** `command/align`, `command/index` and
  `command/snpcall` don't compile and aren't used by `main.go`. `command/align/cmd.go` also still
  contains the old `samtools sort` form. The Go tests don't compile either, and `go vet` reports a
  pre-existing `ReadFrom` signature warning in `command/export`. None of this affects the
  `nasptool` binary.
- **`setup.py` version** (still `1.2.0` at tag `v1.2.1`) and the Python 3.3/3.4 classifiers.
  Those are the maintainer's call.

## Relationship to the bioconda package

As of November 2026, bioconda's `nasp` 1.2.1 build 4 (PR #71307) applies its own equivalent
patches to the 1.2.1 release:
- the `pkg_resources` replacement (via `os.path`)
- the newer `samtools sort` syntax, with samtools pinned to 1.3.1
- the `"rU"` fix in the two installed scripts
- the VCF-export fix
- the SAMtools caller **rewritten** to `bcftools call -c`, where this branch retires it

This branch carries the same fixes, plus the regex and remaining-script fixes, as source changes
for a future upstream release.
