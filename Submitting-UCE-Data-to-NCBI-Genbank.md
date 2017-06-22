1. Find the alignment files for the incomplete matrix containing data from ALL of the loci you enriched (this should be the untrimmed contigs).
1. Prepare an `ncbi.conf` file that contains metadata for all contigs for each sample that looks similar to:

    ```
    [metadata]
    molecule:DNA
    moltype:genomic
    specimen_voucher:{}
    bioproject:PRJNA304409
    biosample:{}

    [organisms]
    abroscopus_albogularis_28164:Abroscopus albogularis
    acanthiza_murina_12152:Acanthiza murina

    [biosamples]
    abroscopus_albogularis_28164:SAMN04301695
    acanthiza_murina_12152:SAMN04301696

    [vouchers]
    abroscopus_albogularis_28164:KU:28164
    acanthiza_murina_12152:KU:12152
    ```

    Use only valid institution codes (which can be found here) in the voucher information. You can also include an `[exclude taxa]` or an `[exclude loci]` section in the `ncbi.conf` file if you wish to exclude some samples or loci.

3. Run the phyluce_ncbi_prep_uce_align_files_for_ncbi_targeted_locus_db code against the config file and the folder of alignments that you are annotating.

    ```
    phyluce_ncbi_prep_uce_align_files_for_ncbi_targeted_locus_db \
        --alignments /path/to/your/alignments \
        --conf ncbi.conf \
        --output fsatbl_directory \
        --input-format nexus
    ```

    This program will create one `.fsa` file and one `.tbl` file for each of your samples.

4. Create metadata file on http://www.ncbi.nlm.nih.gov/WebSub/template.cgi.  Fill in the form and download it as `template.sbt`.

    [[https://github.com/faircloth-lab/home/blob/master/images/template.sbt.png|alt=template.sbt]]
