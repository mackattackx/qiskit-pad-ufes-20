# QubitHub Challenge 3

Use PAD-UFES-20 v1 (CC BY 4.0; authors' repository). Predict ACK, BCC, MEL, NEV, SCC and SEK using clinical smartphone images. Extract 512 features with frozen pretrained ResNet-18, compare PCA(4) with an alternative four-feature method, and train a four-qubit Qiskit component with a six-class head. Evaluate all five prescribed classical/hybrid configurations on the common patient-separated manifest. Primary metric: lesion-level macro-F1. Include paired patient-bootstrap uncertainty and finite-shot sensitivity.

## File Structure

The source files, relative to this repository will be:
```
images
metadata.csv
```

These are not supplied initially. Please extract the PAD-UFES-20 v1 zip file to this repository.
