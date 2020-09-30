*STILL NEEDS UPDATES TO INCLUDE FILTERING -- REPLACE WITH TABLE S1 (RE-GENERATED WITH FINAL WORKFLOW)*

The results will be placed in organized directories inside your Tourmaline directory. The output files of each command are shown for DADA2 paired-end.

## Output of "denoise" rule

```
01-imported/
fastq_illumina_run.log   fastq_pe.qza         fastq_pe_count_describe.md   refseqs.qza
fastq_illumina_run.txt   fastq_pe_count.csv   fastq_se.qza                 reftax.qza

02-output-dada2-pe/00-table-repseqs/
representative_sequences.fasta                 stats.qza
representative_sequences.qza                   table.biom
representative_sequences.qzv                   table.qza
representative_sequences_amplicon_type.txt     table.qzv
representative_sequences_lengths.txt           table_summary_features.txt
representative_sequences_lengths_describe.md   table_summary_samples.txt
```

## Output of "diversity" rule

```
02-output-dada2-pe/01-alignment-tree-taxonomy/
aligned_dna_sequences.fasta                    representative_sequences_properties.pdf
aligned_dna_sequences_gaps.txt                 rooted_tree.qza
aligned_dna_sequences_outliers.csv             taxonomy.qza
aligned_representative_sequences.qza           taxonomy.qzv
masked_aligned_representative_sequences.qza    unrooted_tree.qza
representative_sequences_properties.csv

02-output-dada2-pe/02-tax-diversity/
taxa_barplot.qzv

02-output-dada2-pe/03-alpha-diversity/
alpha_rarefaction.qzv                          observed_features_group_significance.qzv
evenness_group_significance.qzv                observed_features_vector.qza
evenness_vector.qza                            rarefied_table.qza
faith_pd_group_significance.qzv                shannon_group_significance.qzv
faith_pd_vector.qza                            shannon_vector.qza

02-output-dada2-pe/04-beta-diversity/
bray_curtis_distance_matrix.qza                unweighted_unifrac_emperor.qzv
bray_curtis_emperor.qzv                        unweighted_unifrac_group_significance.qzv
bray_curtis_pcoa_results.qza                   unweighted_unifrac_pcoa_results.qza
jaccard_distance_matrix.qza                    weighted_unifrac_distance_matrix.qza
jaccard_emperor.qzv                            weighted_unifrac_emperor.qzv
jaccard_pcoa_results.qza                       weighted_unifrac_pcoa_results.qza
unweighted_unifrac_distance_matrix.qza
```

## Output of "report" rule

```
03-reports/
metadata_summary.md   report_dada2-pe.html   report_dada2-pe.md
```

