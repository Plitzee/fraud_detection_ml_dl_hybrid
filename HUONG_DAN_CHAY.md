# 🚀 HƯỚNG DẪN CHẠY NOTEBOOK - ĐƠN GIẢN

## ✅ Đã Sửa Xong!

Notebook đã được sửa lại và sẵn sàng chạy với dataset `combined_features.csv`

## 📋 CÁC BƯỚC CHẠY

### 1️⃣ Chạy Cell 1: Install XGBoost
```python
pip install xgboost
```

### 2️⃣ Chạy Cell 2: Import Libraries
- Import tất cả thư viện cần thiết
- Bao gồm `time` để benchmark

### 3️⃣ Chạy Cell 3-4: Load Data
- Load file `combined_features.csv`
- Kiểm tra shape và target variable `is_fraud`

### 4️⃣ Chạy Cells EDA (5-16)
- Exploratory Data Analysis
- Visualizations
- Tất cả đã được sửa cho dataset mới

### 5️⃣ Chạy Cells Preprocessing (17-24)
- Feature selection (tự động loại bỏ Customer Id)
- Scaling với StandardScaler
- Train/Test split
- SMOTE oversampling

### 6️⃣ Install Deep Learning Libraries (Cells 35-38)
```python
pip install keras
pip install transformers  # Optional
```

### 7️⃣ Chạy ML Models với Benchmark (Cell 28-29)
- **4 Machine Learning Models**:
  - Logistic Regression
  - Random Forest  
  - XGBoost
  - Decision Tree
- **Tự động in ra**:
  - Accuracy, Precision, Recall, F1-Score, AUC-ROC
  - Training Time, Prediction Time
  - Bảng tổng hợp
  - 4 biểu đồ so sánh

### 8️⃣ Chạy Deep Learning Models với Benchmark (Cell 41-42)
- **5 Deep Learning Models**:
  - Feedforward Neural Network
  - Recurrent Neural Network (LSTM)
  - Vanilla LSTM
  - Bidirectional LSTM
  - Stacked LSTM
- **Tự động in ra**: tương tự ML models

### 9️⃣ Chạy Hybrid Model với Benchmark (Cell 46)
- **Hybrid Model**: Random Forest + XGBoost Ensemble
- **In ra** tất cả metrics + times

### 🔟 Chạy Comprehensive Comparison (Cells 50-51)
- **Cell 50**: Bảng tổng hợp TẤT CẢ models
  - Export ra file `model_benchmark_results.csv`
  - In ra best model cho từng metric
- **Cell 51**: 6 biểu đồ so sánh chi tiết
  - Accuracy, F1-Score, AUC-ROC
  - Training Time
  - Precision vs Recall scatter
  - Top performers comparison

## 🎯 KẾT QUẢ NHẬN ĐƯỢC

### Console Output:
```
================================================================================
MACHINE LEARNING MODELS BENCHMARK
================================================================================
Training Logistic Regression...
Accuracy: 0.XXXX
Precision: 0.XXXX
...

================================================================================
DEEP LEARNING MODELS BENCHMARK
================================================================================
...

================================================================================
HYBRID MODEL (ML + DL Ensemble) BENCHMARK
================================================================================
...

================================================================================
COMPREHENSIVE BENCHMARK COMPARISON: ALL MODELS
================================================================================
[Bảng tổng hợp tất cả models]

BEST MODELS BY METRIC
Best Accuracy: [Model Name] (0.XXXX)
Best F1-Score: [Model Name] (0.XXXX)
...
```

### Visualizations:
- ✅ 4 biểu đồ ML models benchmark
- ✅ 4 biểu đồ DL models benchmark  
- ✅ 6 biểu đồ comprehensive comparison

### File Export:
- ✅ `model_benchmark_results.csv` - Tất cả kết quả benchmark

## ⚠️ LƯU Ý

1. **Đảm bảo file `combined_features.csv` ở cùng thư mục với notebook**
2. **Chạy cells THEO THỨ TỰ từ trên xuống**
3. **Không skip cells** (trừ install libs nếu đã cài)
4. **Deep Learning models mất thời gian** (mỗi model ~30-60 giây với 10 epochs)
5. **RAM**: Cần ít nhất 4GB RAM khả dụng

## 🐛 TROUBLESHOOTING

### Lỗi Memory:
- Giảm `batch_size=64` thay vì 128 trong DL models (Cell 41)

### Training quá lâu:
- Giảm `epochs=5` thay vì 10 trong DL models (Cell 41)

### Lỗi XGBoost:
```python
pip uninstall xgboost
pip install xgboost
```

### Lỗi TensorFlow/Keras:
```python
pip install tensorflow
pip install keras
```

## 📊 METRICS GIẢI THÍCH

- **Accuracy**: Tỷ lệ dự đoán đúng tổng thể
- **Precision**: Trong số dự đoán fraud, bao nhiêu % thực sự là fraud
- **Recall**: Trong số thực tế fraud, bao nhiêu % được phát hiện
- **F1-Score**: Điểm cân bằng giữa Precision và Recall (QUAN TRỌNG!)
- **AUC-ROC**: Khả năng phân biệt fraud/non-fraud
- **Training Time**: Thời gian train model
- **Prediction Time**: Thời gian dự đoán

## 🎉 HOÀN TẤT!

Notebook đã sẵn sàng. Chỉ cần chạy từ Cell 1 đến hết!

**Good luck với fraud detection! 🚀**
