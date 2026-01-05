Welcome to the Bioinfo wiki!

# Bioinformatics Tools - Project Documentation

## Project Overview

This is a practical collection of bioinformatics tools focused on biological sequence data processing and analysis. The project is developed using multiple languages such as Python and R, providing command-line tools for convenient batch processing and automation workflows.

## Tool List

### 1. Seqtool - Sequence Processing Toolkit

**Features Overview:**
- Convert sequence case
- Merge multiple sequences
- Extract specified sequences
- Remove specified sequences
- Batch rename sequences
- Complement sequences (reverse complement)
- Extract sequence information

**Usage:**
All scripts are interactive command-line tools. Simply run them and follow the on-screen prompts.

**Example:**
```bash
python complement_sequences.py
```

**Documentation:** [Seqtool Details](https://github.com/Zmy0912/Bioinfo/blob/master/Seqtool/README.md)

---

### 2. Seqinfo - Genome Annotation Analysis Tool

**Features Overview:**
Extract from genome annotation files in GenBank, GFF, FASTA and other formats:
- Basic Information: Sequence ID, species name, genome length
- Gene Statistics: Total gene count, CDS count
- RNA Statistics: rRNA count, tRNA count, ncRNA count
- Other Information: GC content, topology, taxonomic information, etc.

**Install Dependencies:**
```bash
pip install biopython pandas openpyxl BCBio-GFF
```

**Basic Usage:**
```bash
python genome_annotation_analyzer.py <input_file> [output.xlsx]
```

**Examples:**
```bash
# Analyze GenBank file
python genome_annotation_analyzer.py chloroplast.gb

# Analyze GFF file and specify output
python genome_annotation_analyzer.py annotation.gff result.xlsx
```

**Output Format:** Excel table with 18 fields of detailed statistical information

**Documentation:** [Seqinfo Details](https://github.com/Zmy0912/Bioinfo/blob/master/Seqinfo/README.md)

---

### 3. MISAtool - SSR Parser Tool

**Features Overview:**
- Parse SSR files output by MISA website
- Count SSRs of different types
- Classify and count by repeat unit size (mononucleotide to hexanucleotide)
- Generate detailed table, summary table, and per-sequence statistics table
- Export to Excel and CSV formats

**Install Dependencies:**
```bash
pip install pandas openpyxl
```

**Basic Usage:**
```bash
python misa_parser.py -i input.misa -o result
```

**Output Files:**
- `result_detailed.xlsx` - SSR detailed information table
- `result_by_sequence.xlsx` - Per-sequence statistics table
- `result_summary.xlsx` - Summary statistics table
- CSV format files

**Documentation:** [MISAtool Details](https://github.com/Zmy0912/Bioinfo/blob/master/MISAtool/README.md)

---

### 4. PiPlot - Pi Sliding Window Gene Annotation Tool

**Features Overview:**
- Analyze genomic nucleotide diversity (Pi) sliding window data
- Automatically annotate genes significantly elevated relative to surrounding regions
- Three significance criteria:
  - Relative significance: Gene Pi value is higher than surrounding region average by a certain multiple of standard deviation
  - Absolute significance: Gene Pi value is higher than set absolute threshold
  - Lower threshold: Gene Pi value is lower than set threshold (lowest Pi value genes)
- Smart label layout, automatically avoid overlaps
- Generate high-quality PNG charts and detailed analysis reports

**Install Dependencies:**
```bash
pip install pandas matplotlib numpy
```

**Basic Usage:**
```bash
python pi_plot.py -p Pi.txt -g sequence.gff3
```

**Advanced Parameters:**
```bash
# Combine multiple thresholds
python pi_plot.py -p Pi.txt -g sequence.gff3 \
  --significance-std 2.0 \
  --absolute-threshold 0.05 \
  --lower-threshold 0.01 \
  --output my_plot.png
```

**Output Files:**
- PNG image file (300 DPI)
- `_info.txt` detailed analysis report

**Documentation:** [PiPlot Details](https://github.com/Zmy0912/Bioinfo/blob/master/PiPlot/README.md)

---

## Installation Overview

### Global Dependencies Installation

```bash
# Basic dependencies (applicable to all tools)
pip install pandas openpyxl numpy

# Seqinfo specific
pip install biopython BCBio-GFF

# PiPlot specific
pip install matplotlib

# MISAtool specific
pip install pandas openpyxl
```

### Individual Tool Dependencies

Each tool directory has a `requirements.txt` file that can be installed separately:

```bash
pip install -r Seqinfo/requirements.txt
pip install -r MISAtool/requirements.txt
```

---

## Quick Start

### Scenario 1: Processing FASTA Sequences

1. Use `Seqtool` to convert sequence format:
```bash
cd Seqtool
python text_to_uppercase.py
```

2. Extract specific sequences:
```bash
python extract_sequences.py
```

### Scenario 2: Analyzing Genome Annotations

1. Use `Seqinfo` to analyze GenBank file:
```bash
cd Seqinfo
python genome_annotation_analyzer.py chloroplast.gb
```

2. View the output Excel file for statistical information

### Scenario 3: SSR Analysis

1. Use MISA online tool to generate SSR data
2. Use `MISAtool` to parse:
```bash
cd MISAtool
python misa_parser.py -i input.misa -o result
```

### Scenario 4: Pi Value Visualization

1. Prepare Pi sliding window data and GFF3 gene annotation file
2. Run PiPlot:
```bash
cd PiPlot
python pi_plot.py -p Pi.txt -g sequence.gff3
```

---

## Project Features

 - ✅ **Multi-language Support**: Developed using Python, R and other languages
 - ✅ **Command-line Tools**: Suitable for batch processing and automation
 - ✅ **Interactive Interface**: Clear prompts and feedback
 - ✅ **Rich Format Support**: Supports FASTA, GenBank, GFF and other formats
 - ✅ **Comprehensive Documentation**: Each tool has detailed README
 - ✅ **Open Source and Free**: Suitable for learning and research

---

## System Requirements

- Python 3.6 or higher
- Operating System: Windows, Linux, or macOS
- Depending on the tool, different dependency packages need to be installed

---

## Contributing

Issues and Pull Requests are welcome!

See: [CONTRIBUTING.md](https://github.com/Zmy0912/Bioinfo/blob/master/CONTRIBUTING.md)

---

## License

This project is licensed under the MIT License. See: [LICENSE](https://github.com/Zmy0912/Bioinfo/blob/master/LICENSE)

---

## Contact

For questions or suggestions, please feel free to contact:

📧 **Email**: myzhang0726@foxmail.com
🐛 **Issues**: Submit an Issue in the project repository

---

## Changelog

### v1.1.0 (2026-01-04)
- PiPlot added `--lower-threshold` parameter
- Optimized gene sorting logic
- Support multiple significance type combinations

### v1.0.0 (2026-01-03)
- Initial version release
- Complete toolset and documentation

---

**Thank you for using Bioinformatics Tools!**

