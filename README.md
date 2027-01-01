# PQSign: Quantum-Safe File Signing 

Sign a file with ML-DSA-65 and detect any change to it.

## Demo output
```
VALID: file is genuine
INVALID: file or signature changed   (after editing the file)
```

## ML-DSA vs RSA and ECDSA
![Comparison chart](comparison.png)

ML-DSA has larger keys and signatures. Timings are not a fair speed
comparison: its library is pure Python, the others use native code.

## How to run
Open `PQSign.ipynb` in Google Colab and run the cells in order.

## Limitations
For learning only. The private key is stored unencrypted.
