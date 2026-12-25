# BB84 Quantum Key Distribution & Eavesdropper Detector

Simulates BB84 with Qiskit, including an intercept-resend attack and QBER-based detection (11% threshold).

## Run
Open `BB84_QKD.ipynb` in Jupyter, VS Code or Colab and run all cells.

## Results (2,000 qubits, seed 42)
| Interception | QBER | Decision |
|---|---|---|
| 0% | 0.00% | Accept |
| 25% | 6.83% | Accept |
| 50% | 13.87% | Abort |
| 75% | 18.22% | Abort |
| 100% | 23.19% | Abort |

## Limitations
No channel noise, error correction or privacy amplification.

## Acknowledgement
Prepared with help from Claude (AI). Protocol: Bennett and Brassard, 1984.
