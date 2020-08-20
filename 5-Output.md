## Output of "denoise" rule



## Output of "diversity" rule



## Output of "report" rule







The results will be placed in organized directories inside your Tourmaline directory:

```
01-imported
02-denoised
03-repseqs
04-diversity
05-reports
```

The output files of each command (shown for DADA2 paired-end) are as follows:

##### dada2_pe_denoise (steps 1-2)

```
01-imported/fastq_pe.qza
01-imported/fastq_illumina_run.txt
01-imported/fastq_illumina_run.log
02-denoised/data2-pe/stats.qza
02-denoised/data2-pe/table.qza
02-denoised/data2-pe/representative_sequences.qza
02-denoised/data2-pe/table.qzv
02-denoised/data2-pe/table.biom
02-denoised/data2-pe/table_summary_features.txt
02-denoised/data2-pe/table_summary_samples.txt
02-denoised/data2-pe/representative_sequences.fasta
02-denoised/data2-pe/representative_sequences.qzv
02-denoised/data2-pe/representative_sequences_amplicon_type.txt
02-denoised/data2-pe/representative_sequences_lengths.txt
02-denoised/data2-pe/representative_sequences_lengths_describe.tsv
02-denoised/dada2-pe/representative_sequences_md5_status.txt
```

##### dada2_pe_diversity (steps 3-4)

```
01-imported/refseqs.qza
01-imported/reftax.qza
01-imported/classifier.qza
03-repseqs/dada2-pe/taxonomy.qza
03-repseqs/dada2-pe/taxonomy.qzv
03-repseqs/dada2-pe/aligned_representative_sequences.qza
03-repseqs/dada2-pe/masked_aligned_representative_sequences.qza
03-repseqs/dada2-pe/unrooted_tree.qza
03-repseqs/dada2-pe/rooted_tree.qza
03-repseqs/dada2-pe/aligned_dna_sequences.fasta
03-repseqs/dada2-pe/aligned_dna_sequences_gaps.txt
03-repseqs/dada2-pe/aligned_dna_sequences_gaps_describe.tsv
04-diversity/dada2-pe/taxa_barplot.qzv
04-diversity/dada2-pe/unweighted_unifrac_pcoa_results.qza
04-diversity/dada2-pe/observed_otus_vector.qza
04-diversity/dada2-pe/unweighted_unifrac_emperor.qzv
04-diversity/dada2-pe/weighted_unifrac_pcoa_results.qza
04-diversity/dada2-pe/weighted_unifrac_distance_matrix.qza
04-diversity/dada2-pe/unweighted_unifrac_distance_matrix.qza
04-diversity/dada2-pe/bray_curtis_pcoa_results.qza
04-diversity/dada2-pe/bray_curtis_distance_matrix.qza
04-diversity/dada2-pe/jaccard_pcoa_results.qza
04-diversity/dada2-pe/shannon_vector.qza
04-diversity/dada2-pe/jaccard_distance_matrix.qza
04-diversity/dada2-pe/rarefied_table.qza
04-diversity/dada2-pe/bray_curtis_emperor.qzv
04-diversity/dada2-pe/faith_pd_vector.qza
04-diversity/dada2-pe/jaccard_emperor.qzv
04-diversity/dada2-pe/evenness_vector.qza
04-diversity/dada2-pe/weighted_unifrac_emperor.qzv
04-diversity/dada2-pe/alpha_rarefaction.qzv
04-diversity/dada2-pe/unweighted_unifrac_group_significance.qzv
# ADD OTHER ALPHA AND BETA DIVERSITY GROUP SIGNIFICANCE FILES
```

##### dada2_pe_report (step 5)

```
01-imported/fastq_pe_count.csv
01-imported/fastq_pe_count_describe.tsv
05-reports/processing.txt
05-reports/report_dada2-pe.txt
```
