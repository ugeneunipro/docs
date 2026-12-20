---
title: "Multiple Sequence Opening"
weight: 1500
---

# Multiple Sequence Opening

## One file containing multiple sequences

When you open a multi-sequence file such as a FASTA file, UGENE may show the **Sequence Reading Options** dialog. Use the file preview to identify the sequences, then choose how to open them.

- **As separate sequences in sequence viewer** opens each sequence separately.
- **Merge sequences into a single sequence to show in sequence viewer** joins the sequences end to end. Set how many unknown symbols to insert between them (N for nucleotides or X for amino acids).
- **Join sequences into alignment and open in multiple alignment viewer** opens the sequences as rows in the alignment editor.
- **Map reads to a reference sequence** opens the short-read mapping dialog, where you can choose the reference. This option is available for short sequences when a read aligner is available.

## Several sequence files

To open multiple sequences, use the _File->Open_ menu item or the _Open_ toolbar button. Hold _Ctrl_ to select several sequences and click the _Open_ button. The following dialog will appear:

![](/images/65929449/65929450.png)

The following parameters are available:

_Separate sequence mode_ - Opens the sequences as separate sequences.

_Merge sequence mode_ - Merges sequences into one sequence with a selected number of unknown symbols between sequences.

_Join sequences into alignment_ - Joins sequences into alignment.

_Save document_ - Saves the document to the selected location.

You can also change the order of the sequences using the up and down arrows.

Choose the parameters and click the _Open_ button. The sequences will be opened in the selected mode.

In the _Separate sequence mode_, sequences will be opened as separate entities in the selected order. You can change the sequences' order by dragging and dropping them in the sequence view.