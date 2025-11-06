# Fraud Detection Hybrid Model - Benchmark Guide

## 📊 Tổng Quan (Overview)

Notebook này đã được cập nhật để chạy trên dataset `combined_features.csv` của bạn và bao gồm **benchmark chi tiết** cho tất cả các models.

## 🚀 Các Thay Đổi Chính (Main Changes)

### 1. **Data Loading**
- ✅ Đã thay đổi từ PaySim dataset sang `combined_features.csv`
- ✅ Tự động load file từ thư mục hiện tại
- ✅ Target variable: `is_fraud` (thay vì `isFraud`)
- ✅ Loại bỏ `Customer Id` column

### 2. **Feature Preprocessing**
- ✅ Tự động xử lý tất cả features numeric từ dataset
- ✅ StandardScaler để chuẩn hóa dữ liệu
- ✅ Handle missing values
- ✅ Giữ nguyên các features network (degree_centrality, betweenness_centrality, etc.)

### 3. **Benchmarking System** ⭐

Mỗi model được đo lường với các metrics sau:

#### Performance Metrics:
- **Accuracy**: Độ chính xác tổng thể
- **Precision**: Tỷ lệ fraud detection chính xác
- **Recall**: Tỷ lệ phát hiện được fraud thực tế
- **F1-Score**: Điểm cân bằng giữa Precision và Recall
- **AUC-ROC**: Diện tích dưới đường cong ROC

#### Time Metrics:
- **Training Time**: Thời gian huấn luyện model (seconds)
- **Prediction Time**: Thời gian dự đoán trên test set (seconds)

### 4. **Models Tested**

#### Machine Learning Models:
1. Logistic Regression
2. Random Forest
3. XGBoost
4. Decision Tree

#### Deep Learning Models:
1. Feedforward Neural Network (FNN)
2. Recurrent Neural Network (LSTM)
3. Vanilla LSTM
4. Bidirectional LSTM
5. Stacked LSTM

#### Hybrid Model:
- Ensemble của Random Forest + XGBoost (VotingClassifier)

## 📈 Benchmark Outputs

### 1. **Console Output**
Mỗi model sẽ in ra:
```
Training [Model Name]...
Accuracy: X.XXXX
Precision: X.XXXX
Recall: X.XXXX
F1-Score: X.XXXX
AUC-ROC: X.XXXX
Training Time: X.XXXXs
Prediction Time: X.XXXXs
```

### 2. **Comparison Tables**
- ML Models Benchmark Summary
- DL Models Benchmark Summary
- Comprehensive Comparison (All Models)

### 3. **Visualizations**

#### Individual Model Type Visualizations:
- **ML Models**: 4 biểu đồ (Accuracy, Training Time, F1-Score, AUC-ROC)
- **DL Models**: 4 biểu đồ (Accuracy, Training Time, F1-Score, AUC-ROC)

#### Comprehensive Comparison (6 plots):
1. **Accuracy Comparison**: So sánh độ chính xác tất cả models
2. **F1-Score Comparison**: So sánh F1-Score
3. **AUC-ROC Comparison**: So sánh AUC-ROC
4. **Training Time**: So sánh thời gian training
5. **Precision vs Recall Scatter**: Scatter plot precision vs recall
6. **Top Performers Comparison**: So sánh các model tốt nhất

### 4. **CSV Export**
Kết quả benchmark được lưu vào: `model_benchmark_results.csv`

## 🎯 Cách Chạy (How to Run)

### Bước 1: Install Dependencies
```python
# Cell 1 - Install XGBoost
pip install xgboost

# Cell 46 - Install Keras
pip install keras

# Cell 47 - Install Transformers (optional)
pip install transformers
```

### Bước 2: Chạy Tuần Tự
Chạy các cells theo thứ tự từ trên xuống:

1. **Import Libraries** (Cell 2)
2. **Load Data** (Cell 4) - Load combined_features.csv
3. **EDA** (Cells 5-14) - Exploratory Data Analysis
4. **Data Preprocessing** (Cells 15-23)
5. **SMOTE Oversampling** (Cell 24)
6. **ML Models Training** (Cell 26) - Với benchmark
7. **ML Benchmark Visualization** (Cell mới)
8. **DL Models Training** (Cell 50) - Với benchmark
9. **DL Benchmark Visualization** (Cell mới)
10. **Hybrid Model** (Cell 56) - Với benchmark
11. **Comprehensive Comparison** (Cells cuối)

### Bước 3: Xem Kết Quả
- Console: Xem metrics in ra
- Visualizations: Các biểu đồ so sánh
- CSV: Mở file `model_benchmark_results.csv`

## 📊 Best Practices

### Để có kết quả tốt nhất:
1. ✅ Chạy đủ epochs cho DL models (mặc định: 10)
2. ✅ Đảm bảo đủ RAM cho SMOTE oversampling
3. ✅ Có thể giảm số features nếu training quá lâu
4. ✅ Monitor training progress qua console output

### Troubleshooting:
- **Memory Error**: Giảm batch_size trong DL models
- **Too Slow**: Giảm số features hoặc epochs
- **Low Accuracy**: Cần tune hyperparameters

## 🎓 Hiểu Kết Quả (Understanding Results)

### Best Model Selection:
- **Accuracy**: Model có độ chính xác cao nhất
- **F1-Score**: Model cân bằng tốt nhất (quan trọng với imbalanced data)
- **Training Time**: Model nhanh nhất để train
- **AUC-ROC**: Model phân biệt fraud/non-fraud tốt nhất

### Trade-offs:
- Deep Learning thường chậm hơn nhưng có thể accurate hơn
- ML Models nhanh hơn và dễ interpret hơn
- Hybrid Model có thể cân bằng giữa speed và performance

## 📁 Output Files

1. **model_benchmark_results.csv**: Toàn bộ kết quả benchmark
2. **Visualizations**: Các plots hiển thị trong notebook
3. **Console logs**: In ra trong notebook

## 🔍 Key Features

✅ Automatic data loading từ combined_features.csv
✅ Comprehensive benchmarking system
✅ Time tracking (training + prediction)
✅ Performance metrics (Accuracy, Precision, Recall, F1, AUC-ROC)
✅ Visual comparisons
✅ CSV export
✅ Best model identification
✅ SMOTE oversampling cho imbalanced data
✅ Ready-to-run cells

## 🎉 Happy Training!

Notebook đã sẵn sàng để chạy. Chỉ cần chạy cells theo thứ tự và xem kết quả benchmark chi tiết!
