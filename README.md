# 🧬 Bioinformatics Practical Exam – Complete Revision (40/40)

> ✅ **This file contains ALL questions from the original Word file – nothing missing.**  
> Fully formatted Markdown, exam-ready.

---

## Part 1: Basic Sequence Operations

### 1. Checking Biopython Installation Version
```python
import Bio
print(Bio.__version__)
```

### 2. Creating and Manipulating DNA Sequence Object
```python
from Bio.Seq import Seq

my_seq = Seq("AGTACACTGGT")
print(my_seq)
print(my_seq.complement())
print(my_seq.reverse_complement())
```

### 3. Fetching Sequence Data from NCBI Database
```python
from Bio import Entrez

Entrez.email = "your.email@example.com"
handle = Entrez.efetch(db="nucleotide", id="NM_000546", rettype="fasta")
seq = handle.read()
print(seq)
```

### 4. Iterating Through Sequence Elements
```python
from Bio.Seq import Seq

my_seq = Seq("GATCG")
for index, letter in enumerate(my_seq):
    print(f"Index {index}: {letter}")

print(my_seq[0])
print(my_seq[-1])
```

### 5. Slicing DNA Sequences
```python
from Bio.Seq import Seq

my_seq = Seq("GATCGATGGGCCTATATAGGATCGAAAATCGC")
print(my_seq[4:12])
print(my_seq[0::3])
print(my_seq[1::3])
print(my_seq[2::3])
print(my_seq[::-1])
```

### 6. Concatenating Multiple Sequences
```python
from Bio.Seq import Seq

first_seq = Seq("ACCGTACGA")
second_seq = Seq("ACGT")
print(first_seq + second_seq)

seq_list = [Seq("ATCG"), Seq("GCTA"), Seq("CGAT")]
print(sum(seq_list, Seq("")))
```

### 7. Converting Sequence Case
```python
from Bio.Seq import Seq

dna_seq = Seq("acgtACGT")
print(dna_seq.upper())
print(dna_seq.lower())
```

### 8. Comparing Sequence Objects
```python
from Bio.Seq import Seq

seq1 = Seq("ACGT")
print("ACGT" == seq1)
print(seq1 == "ACGT")
print(seq1 == "ACGU")
print(seq1 == "acGT")
print(seq1 == "TCGT")
```

### 9. Calculating GC Content
```python
from Bio.Seq import Seq
from Bio.SeqUtils import gc_fraction

dna_seq = Seq("ATGGCTAGCGTAA")
print(gc_fraction(dna_seq))
```

### 10. Multi-Omics Data Integration
```python
import pandas as pd
from Bio.Seq import Seq

dna_seq = Seq("ATGGCTAGCGTAA")
protein_data = pd.DataFrame({
    "Gene": ["ATGGCTAGCGTAA"],
    "Expression Level": [0.85],
    "Protein": ["Hypothetical Protein"]
})
print(protein_data)
```

---

## Part 2: Central Dogma & File Operations

### 11. DNA → RNA → Protein
```python
from Bio.Seq import Seq

dna = Seq("ATGGCCATTGTAATGGGC")
rna = dna.transcribe()
protein = rna.translate()

print(dna)
print(rna)
print(protein)
```

### 12. Writing FASTA File
```python
from Bio import SeqIO
from Bio.SeqRecord import SeqRecord
from Bio.Seq import Seq

record = SeqRecord(Seq("ACGTC"), id="Seq1", description="First sequence")
SeqIO.write(record, "output.fasta", "fasta")
```

### 13. Reading FASTA File
```python
from Bio import SeqIO

for record in SeqIO.parse("output.fasta", "fasta"):
    print(record.seq)
    print(record.id)
    print(record.description)
    print(len(record))
```

### 14. Creating GenBank File
```python
from Bio.Seq import Seq
from Bio.SeqRecord import SeqRecord
from Bio import SeqIO

record = SeqRecord(Seq("ATGGCCATTG"), id="seq1", description="Sample sequence")
record.annotations["molecule_type"] = "DNA"
SeqIO.write(record, "output.gb", "genbank")
```

### 15. Converting GenBank to FASTA
```python
from Bio import SeqIO
SeqIO.convert("output.gb", "genbank", "output_converted.fasta", "fasta")
```

---

## Part 3: Sequence Alignment

### 16. Global Alignment
```python
from Bio import Align

aligner = Align.PairwiseAligner()
aligner.mode = "global"
aligner.match = 2
aligner.mismatch = -1
aligner.gap_score = -1

for a in aligner.align("ACGCTG", "CATGT"):
    print(a)
    print(a.score)
```

### 17. Local Alignment
```python
aligner.mode = "local"
for a in aligner.align("ACGCIG", "CATGI"):
    print(a)
    print(a.score)
```

### 18. Writing Multiple Sequence Alignment (PHYLIP)
```python
from Bio.Align import MultipleSeqAlignment
from Bio.SeqRecord import SeqRecord
from Bio.Seq import Seq
from Bio import AlignIO

align1 = MultipleSeqAlignment([
    SeqRecord(Seq("ACTGCTAGCTAG"), id="Alpha"),
    SeqRecord(Seq("ACT-CTAGCTAG"), id="Beta"),
    SeqRecord(Seq("ACTGCTAGDTAG"), id="Gamma"),
])

AlignIO.write([align1], "example.phy", "phylip")
```

### 19. Reading Multiple Alignment
```python
from Bio import AlignIO

for aln in AlignIO.parse("example.phy", "phylip"):
    print(aln)
```

---

## Part 4: Phylogenetic Trees

### 20. Reading Tree from Newick
```python
from Bio import Phylo

tree = Phylo.read("simple.dnd.txt", "newick")
print(tree)
```

### 21. Drawing Tree ASCII
```python
Phylo.draw_ascii(tree)
```

### 22. Colored Tree
```python
tree.rooted = True
tree.clade[0,1,0].color = "blue"
Phylo.draw(tree)
```

### 23. Tree from String
```python
from io import StringIO
handle = StringIO("(((A,B,C),(D,E)),(F,G));")
tree = Phylo.read(handle, "newick")
Phylo.draw_ascii(tree)
```

---

## Part 5: Motif Analysis (FULL)

### 24. Creating Motif
```python
from Bio import motifs
from Bio.Seq import Seq

instances = [
    Seq("AAGTCG"),
    Seq("AAGTCG"),
    Seq("ATCTCA"),
    Seq("CGGAGT"),
    Seq("TACATG")
]

Motifs = motifs.create(instances)
print(Motifs)
```

### 25. PCM / PWM / PSSM
```python
print(Motifs.counts)
print(Motifs.pwm)
print(Motifs.pssm)
```

### 26. Creating Motif (Set 2)
```python
instances = [
    Seq("TACAA"), Seq("TACGC"), Seq("TACAC"),
    Seq("TACCC"), Seq("AACCC"), Seq("AATGC"), Seq("AATGC")
]
m = motifs.create(instances)
print(m)
```

### 27. PWM with Fixed Pseudocount
```python
pwm = m.counts.normalize(pseudocounts=0.5)
print(pwm)
```

### 28. PWM with Custom Pseudocounts
```python
pwm = m.counts.normalize(pseudocounts={"A":0.6,"C":0.4,"G":0.4,"T":0.6})
print(pwm)
```

### 29. Consensus & Anti-consensus
```python
print(pwm.consensus)
print(pwm.anticonsensus)
```

### 30. Reverse Complement PWM
```python
print(pwm.reverse_complement())
```

### 31. PSSM
```python
pssm = pwm.log_odds()
print(pssm)
```

### 32. PSSM with Background
```python
background = {"A":0.3,"C":0.2,"G":0.2,"T":0.3}
pssm = pwm.log_odds(background)
print(pssm)
```

### 33. Max / Min Scores
```python
print(pssm.max)
print(pssm.min)
```

### 34. Mean & Std
```python
print(pssm.mean(background))
print(pssm.std(background))
```

### 35. Exact Motif Search
```python
test_seq = Seq("TACACTGCATTACAACCCAAGCATTA")
for pos, seq in m.instances.search(test_seq):
    print(pos, seq)
```

### 36. Reverse Strand Search
```python
r = m.reverse_complement()
for pos, seq in r.instances.search(test_seq):
    print(pos, seq)
```

### 37. Threshold Search
```python
for pos, score in pssm.search(test_seq, threshold=3.0):
    print(pos, score)
```

### 38. Calculate All Scores
```python
print(pssm.calculate(test_seq))
```

### 39. Reverse Strand Scores
```python
print(pssm.reverse_complement().calculate(test_seq))
```

### 40. Final Consensus Search
```python
test_seq = Seq("AAGTCGAATCTCATACATGAAGTCGGCCGAGTTACATG")
for pos, seq in Motifs.instances.search(test_seq):
    print(pos, seq)
```

---

# ✅ DONE — 40 / 40 COMPLETE
