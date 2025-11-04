# DNA Input Frequently Asked Questions

## Does DNA have separate input like protein does?

**No, GraphSite does NOT require DNA sequence or structure as input.**

## How does the model predict DNA binding without DNA input?

GraphSite is trained to predict **general DNA-binding sites** on proteins. The model learns structural and sequence patterns that characterize DNA-binding residues from a training dataset of known protein-DNA complexes. During prediction:

1. **Input**: Only protein information is provided
   - Protein structure (PDB file from AlphaFold2)
   - AlphaFold2 single representation (384-dim feature matrix)
   - Optional: Evolutionary features (PSSM, HMM from sequence databases)

2. **Output**: A probability score for each amino acid residue in the protein
   - High scores indicate residues likely to bind DNA
   - The model does NOT predict binding to a specific DNA sequence

## What DNA is the model predicting binding to?

The model predicts residues that can bind to **DNA in general**, not to any specific DNA sequence. It identifies protein residues with:
- Structural characteristics common in DNA-binding sites
- Evolutionary conservation patterns
- Spatial arrangements typical of DNA-binding interfaces

## Input Requirements Summary

| Component | Protein | DNA |
|-----------|---------|-----|
| Structure | ✓ Required (.pdb) | ✗ Not needed |
| Sequence | ✓ Extracted from PDB | ✗ Not needed |
| Features | ✓ AlphaFold2 single rep | ✗ Not needed |
| Evolutionary info | ✓ Optional (PSSM/HMM) | ✗ Not needed |

## Training Data Format

The training datasets (e.g., `DNA_Train_573.fa`) contain:
- Protein sequences
- Binary labels (0 or 1) for each residue indicating whether it binds DNA

Example from training data:
```
>protein_id
MKTAYIAKQRQISFVKSHFSRQ...  (protein sequence)
0000001111110000000000...  (binding labels: 1=binds DNA, 0=doesn't bind)
```

These labels were determined from experimental structures of protein-DNA complexes, where residues in contact with DNA are marked as 1.

## Why this approach?

This is a **sequence-based binding site prediction** task, not a **protein-DNA docking** task:
- **Binding site prediction**: Identifies which protein residues can bind DNA (what GraphSite does)
- **Protein-DNA docking**: Predicts how a specific protein binds to a specific DNA sequence (requires DNA input)

GraphSite solves the first problem, making it useful for:
- Identifying DNA-binding proteins
- Analyzing DNA-binding domains
- Guiding mutagenesis experiments
- Functional annotation of proteins

## Related Questions

**Q: Can I predict binding to a specific DNA sequence?**  
A: No, GraphSite predicts general DNA-binding propensity. For sequence-specific prediction, you would need a protein-DNA docking tool.

**Q: How accurate are the predictions?**  
A: The model uses a threshold (default 0.28 for the full model) to classify residues as binding or non-binding. Performance metrics are reported in the paper (Briefings in Bioinformatics, 2022).

**Q: Can I use this for RNA-binding site prediction?**  
A: GraphSite is specifically trained for DNA-binding sites. Performance on RNA-binding sites would need separate validation.
