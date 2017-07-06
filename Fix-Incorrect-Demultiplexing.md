```
Title:       Fix Incorrect Demultiplexing
Project:     faircloth-lab documentation project  
Author:      Brant Faircloth  
Affiliation: faircloth-lab  
Web:         http://faircloth-lab.org  
Date:        6 July 2017
```

# Purpose

Sometimes, you get your data back from the sequencer, and you find that you have no data for some (many?) samples.  This usually results from the fact that you've made a mistake in getting the correct indexes to the sequencing facility.  Often, they are simply in the wrong orientation and you'll need to reverse complement one of the indexes to fix the problem and have your sequencing center demultiplex your data again.

Other times, the problem is a little more difficult.  This usually happens when a few indexes are mis-specified - so you get zero data for those samples, but lots of data from others.  This also usually results in *really* large `Undetermined_R1_001.fastq.gz` and `Undetermined_R1_001.fastq.gz` files.  Here's how I go about diagnosing the problem and potentially fixing it.

# Steps

1. First, it's always good to get an idea of read counts for a given batch of samples.  If you have all of your `R1` and `R2` files in a directory, you can use something like the following to count reads in each file:

    ```
    for i in *_R1_*; do echo $i; gunzip -c $i | wc -l; done

    009-03_Diprionidae_Neodiprion_edulicolus_R1_001.fastq.gz
    411108
    014-03B_Diprionidae_Neodiprion_sp__R1_001.fastq.gz
    784044
    016-03_Diprionidae_Neodiprion_ventralis_R1_001.fastq.gz
    1364944
    019-01_Diprionidae_Gilpinia_frutetorum_R1_001.fastq.gz
    278648
    044-03_Diprionidae_Neodiprion_autumnalis_R1_001.fastq.gz
    641604
    069-02_Diprionidae_Neodiprion_sertifer_R1_001.fastq.gz
    122256
    080-02_Diprionidae_Neodiprion_nanulus_nanulus_R1_001.fastq.gz
    271664
    090-03_Diprionidae_Neodiprion_nr._demoides_R1_001.fastq.gz
    354608
    ```

    These are *line* counts, so be sure to divide these by 4.  A pro-tip is that you can turn this into columns using the following find `(.*)\n(.*)\n*` and replace `$1,$2\n`.
