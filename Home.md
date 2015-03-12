Welcome to the shell_scripts wiki!

## covgc_plot.sh

For use on the lundberg DNA server to see a coverage/gc_content plot of your smrtanalysis HGAP assemblies.

The two python programs required are availibe here:
[fasta_analyzer.py](https://github.com/karlsten/summer-course/blob/master/fasta_analyzer.py)
and here:
[contig_average_coverage.py](https://github.com/karlsten/misc/blob/master/misc/contig_average_coverage.py)
which have to be accessable from your $PATH

Usage:

    covgc_plot.sh <smrtanalysis job number> <coverage file output prefix>