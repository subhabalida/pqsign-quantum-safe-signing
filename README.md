# PQSign: Quantum-Safe File Signing 
PQSign signs files with ML-DSA, a post-quantum signature standard, and detects any later changes. Includes a size and speed comparison of ML-DSA with RSA and ECDSA, with charts. Built in Python on Google Colab as a learning project.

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
