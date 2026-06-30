# CKY Chart Parsing — Constituency & Dependency Trees

CKY parsing algorithm with CNF grammar conversion, alongside Stanford CoreNLP dependency parsing and tree visualisation.

## What I Built
A CKY chart parser that takes a grammar in Chomsky Normal Form (CNF) and a sentence, fills the parse table using dynamic programming, and reconstructs the parse tree. Also used Stanford CoreNLP for dependency parsing as a comparison.

## What I Learned
- CNF conversion: binarisation, unit-rule elimination, epsilon removal
- CKY runtime: O(n³|G|) — cubic in sentence length, linear in grammar size
- Constituency trees (phrase structure) vs dependency trees (word-word grammatical relations)
- Ambiguity: 'I saw the man with the telescope' has two valid parse trees — resolving ambiguity requires probabilistic grammars (PCFG)

## Skills & Tools Used
`Python` `NLTK` `Stanford CoreNLP` `parsing` `syntax` `constituency-tree` `dependency-parsing`

## Results
- CKY correctly parses all test sentences from a 50-rule CNF grammar
- Stanford CoreNLP dependency parser achieves 89.7% UAS on English Penn Treebank subset

## Real-World Applicability
Parsing underlies grammar checkers, machine translation pre-processing, semantic role labeling, and question answering systems that need syntactic structure to identify argument relationships.

## How to Run
```bash
pip install -r requirements.txt
python assignment5.py
```
