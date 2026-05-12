# Praktikum Kecerdasan Buatan - Pertemuan 6

Implementasi Neural Network menggunakan Python untuk menyelesaikan masalah **OR** (Perceptron) dan **XOR** (Backpropagation).

## Struktur Program

### 1. Perceptron
| File | Deskripsi |
|------|-----------|
| [Perceptron.py](Perceptron.py) | Kelas Perceptron dengan fungsi aktivasi bipolar |
| [Perceptron_or.py](Perceptron_or.py) | Main program untuk menyelesaikan masalah OR |

**Masalah OR:**
- Input: `[1,1], [1,-1], [-1,1], [-1,-1]`
- Target: `[1], [1], [1], [-1]`
- Parameter: learning rate = 0.1, max epoch = 10
- Output: [HasilPerceptron.txt](HasilPerceptron.txt)

### 2. Backpropagation
| File | Deskripsi |
|------|-----------|
| [Backpropagation.py](Backpropagation.py) | Kelas Backpropagation dengan arsitektur 2-2-1 |
| [Backpropagation_xor.py](Backpropagation_xor.py) | Main program untuk menyelesaikan masalah XOR |

**Masalah XOR:**
- Input: `[1,1], [1,-1], [-1,1], [-1,-1]`
- Target: `[-1], [1], [1], [-1]`
- Parameter: learning rate = 0.3, max epoch = 1000, target error = 0.001
- Output: [hasilBackpropagation.txt](hasilBackpropagation.txt)

## Arsitektur

### Perceptron (2-1)
```
Input(X1, X2) -> Bobot -> Sum -> Aktivasi Bipolar -> Output
```

### Backpropagation (2-2-1)
```
Input(X1, X2) -> Hidden Layer(2 neuron) -> Output Layer(1 neuron) -> Output
```

## Cara Menjalankan

### Perceptron (Masalah OR)
```bash
python Perceptron_or.py
```

### Backpropagation (Masalah XOR)
```bash
python Backpropagation_xor.py
```

## Dependency
- Python 3.x
- NumPy
- Matplotlib

Install dependency:
```bash
pip install numpy matplotlib
```

## Output
- Setiap program menyimpan hasil pelatihan ke file `.txt`
- Grafik decision boundary (Perceptron) ditampilkan setiap epoch
- Grafik error (Backpropagation) ditampilkan setelah pelatihan selesai