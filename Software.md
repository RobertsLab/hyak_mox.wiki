```
$/gscratch/srlab/programs 
anaconda3	 canu		   GARM_v0.7.5	    jsoncpp-1.8.4  MUMmer3.23	      picard-2.9.1    redundans			     snap			       supernova-2.0.0
argparse-1.4.0	 celera		   GATK		    last-852	   ncbi-blast-2.6.0+  pilon	      resources			     SOAPdenovo2		       tmhmm-2.0c
bcl2fastq-v2.20  cutadapt-1.16	   gcc		    MaSuRCA-3.2.3  networkx-1.11      pitchfork       samtools-1.4		     SOAPec_bin_v2.03		       transdecoder
bin		 decorator-4.0.11  get-pip.py	    mdust	   networkx2	      platanus_1.2.4  scripts			     SparseAssembler		       TrimGalore-0.4.5
bowtie2-2.1.0	 FastaIndex	   git-sym	    Metassembler   PBSuite	      pyScaf	      setuptools-36.0.1		     sqlite			       Trimmomatic-0.36
bsmap-2.89	 FastQC		   graphviz-2.40.1  minimap	   pecan	      quast-4.5       signalp-4.1		     SSPACE-LongRead_v1-1	       trinity
bwa-0.7.15	 gapcloser-1.12    hmmer-3.1b2	    mummer	   perl		      racon	      smrtanalysis_2.3.0.140936.run  SSPACE-STANDARD-3.0_linux-x86_64  trinotate
```

---

```
$/gscratch/srlab/programs/bin
argparse.py  bowtie2  bsmap  cutadapt  fastqc  multiqc	quast.py  README.txt  samtools	trim_galore
```

This directory  contains symlinks (i.e. shortcuts) to various programs and will simplify adding programs to your "system" $PATH (for many programs, this is not necessary, so you may not need/want to bother).

To add this directory (and it's programs) to your system $PATH, type the following in your Mox login node command prompt:

```printf "%s\n%s" "# Prepend bioinformatics stuff to PATH" "PATH=/gscratch/srlab/programs/bin:$PATH" >> ~/.bash_profile```

<em>To make the above command active, type ```bash``` at the command prompt (you only need to do this one time; your changes will be loaded each time you login).</em>

---

You should also add our custom modules directory to your `~/.bashrc` file. Modules are useful for certain software that has specific $PATH requirements. See the modules directory for more info on what custom modules are available (`/gscratch/srlab/programs/modules`).

```
printf "\n%s\n%s\n%s" "# Prepend custom modules to system ${MODULEPATH}" "MODULEPATH=/gscratch/srlab/programs/modules:${MODULEPATH}" "export MODULEPATH" \
>> ~/.bashrc
```

<em>To make the above command active, type ```bash``` at the command prompt (you only need to do this one time; your changes will be loaded each time you login).</em>