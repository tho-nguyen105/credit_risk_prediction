# Credit Risk Prediction

Đồ án dự đoán rủi ro tín dụng (Credit Risk Prediction) sử dụng Machine Learning.

## Cấu trúc thư mục

```text
credit_risk_prediction/
├── data/
│   └── Credit Risk Dataset.xlsx   # Tập dữ liệu gốc
├── notebook/
│   └── DoAn2_Colab.ipynb          # Notebook khám phá, xử lý dữ liệu và huấn luyện mô hình
├── .gitignore                     # Danh sách file/thư mục bỏ qua khi đẩy lên Git
├── README.md                      # Tài liệu mô tả dự án
└── requirements.txt               # Danh sách thư viện Python cần thiết
```

## Cài đặt & chạy dự án

### Cách 1: Chạy trên Google Colab
Mở trực tiếp file `notebook/DoAn2_Colab.ipynb` trên Google Colab và tải lên file dữ liệu `data/Credit Risk Dataset.xlsx`.

### Cách 2: Chạy trên máy cá nhân (Local)

```bash
# 1. Tạo và kích hoạt môi trường ảo (Windows PowerShell)
python -m venv .venv
.venv\Scripts\Activate.ps1

# 2. Cài đặt thư viện
pip install -r requirements.txt

# 3. Mở Jupyter Notebook
jupyter notebook notebook/DoAn2_Colab.ipynb
```
