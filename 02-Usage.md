# Usage
## Using kmasker.pl: The user interface
Sorry this is not implemented, yet!
## Running kmasker steps manual
**At the moment this is your only option**
### Generating the index file with Jellyfish
Kmasker uses Jellyfish for counting kmers. Jellyfish needs to create an index before any other steps can be done. 
You can create the index out of *Next-Generation-Sequencing-Reads* or a genome file. In the second case you can only detect repetitive elements with the kmers in your genome assembly. For this reason the usage of the underlying reads is recommended.
Be sure to read the [Jellyfish documentation](http://www.genome.umd.edu/docs/JellyfishUserGuide.pdf) (especially the part about counting kmers).

#### Example to run Jellyfish
```
jellyfish count -m 21 -s 24G -t 30 -o your_output.jf reads.fasta
```
In the example m is the length of the kmers, 24G is the size of Jellyfishs hash and 30 processes will be used. For more information please consult [Jellyfish documentation](http://www.genome.umd.edu/docs/JellyfishUserGuide.pdf).

### Generating an occ file
The occ file stores the information about how often the kmer starting at the specific position was counted. For the last k-1 bases just zero is printed.
To generate an occ file just do the following:
```
make_occ your_output.jf your.fasta > your.occ
```
Read in [[01 Installation]] about compiling this tool. 
### Normalizing the occ file
You can normalize the occ file. This means all values will be divided by your sequencing depth. You can achieve this be running:
```
./norm.pl --depth YOURDEPTH --occ your.occ
``` 
The output will be oldprefix_normalized.occ.
### Mask your FASTA file
Finally you can mask your fasta file (genomic or reads) with the following statement:
```
./masker.pl --fasta your.fasta --your.occ --repT 40
```
If you normalized your occ file, you have to take the your_normalized.occ file. Every value higher than repT will be replaced by 'X' in the fasta file. The ouput of this script is freakmasked_RT40.oldprefix.fa
