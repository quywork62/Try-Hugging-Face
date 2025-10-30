# 🤗 HuggingFace Tutorial - Step-by-Step Guide

This project provides hands-on examples with HuggingFace Datasets and Transformers. Follow the step-by-step guide below to run successfully.

## 📋 System Requirements

- **Python 3.8+** (recommended Python 3.9 or 3.10)
- **Windows 10/11** or macOS/Linux
- **Minimum 4GB RAM** (recommended 8GB+)
- **Internet connection** to download datasets and models

## 🚀 Step-by-Step Guide

### STEP 1: Check Python Installation
```cmd
# Open Command Prompt (cmd) and check Python
python --version
```
**Expected result:** `Python 3.8.x` or higher

**If error "python is not recognized":**
- Download Python from: https://www.python.org/downloads/
- Check "Add Python to PATH" during installation

### STEP 2: Create Virtual Environment
```cmd
# Navigate to project directory
cd E:\try-huggingface-main

# Create virtual environment
python -m venv huggingface_env

# Activate virtual environment
huggingface_env\Scripts\activate
```
**Expected result:** Command line shows `(huggingface_env)` at the beginning

### STEP 3: Update pip
```cmd
# Update pip to avoid errors
python -m pip install --upgrade pip
```
**Expected result:** "Successfully installed pip-xx.x.x"

### STEP 4: Install Dependencies
```cmd
# Install all required packages
pip install -r requirements.txt
```

**If errors occur, try step by step:**
```cmd
# Step 4a: Install basic packages
pip install ipywidgets ipykernel jupyter

# Step 4b: Install HuggingFace packages
pip install --only-binary=all transformers datasets huggingface_hub

# Step 4c: Install PyTorch
pip install torch sentencepiece
```

### STEP 5: Install Jupyter Kernel
```cmd
# Register virtual environment with Jupyter
python -m ipykernel install --user --name=huggingface_env --display-name="HuggingFace Environment"
```

### STEP 6: Start Jupyter Notebook
```cmd
# Launch Jupyter Notebook
jupyter notebook
```
**Expected result:** Browser automatically opens with Jupyter interface

### STEP 7: Run Notebooks
1. **In Jupyter browser:**
   - Click on `notebooks/` folder
   - Select `try-datasets-fixed.ipynb` or `try-transformers-fixed.ipynb`

2. **Select correct kernel:**
   - Menu: Kernel → Change Kernel → "HuggingFace Environment"

3. **Run cells:**
   - Press `Shift + Enter` to run each cell
   - Or Menu: Cell → Run All

## 📊 Check Results

### ✅ Signs of Success:
- No red error messages
- Models load successfully
- Datasets display correctly
- Text generation works

### ❌ Signs of Errors:
- ImportError (missing packages)
- ConnectionError (network issues)
- OutOfMemoryError (insufficient RAM)

## 🛠️ Common Error Solutions

### Error 1: "Failed building wheel for tokenizers"
```cmd
# Solution:
python -m pip install --upgrade pip
pip install --only-binary=all transformers
```

### Error 2: "No module named 'transformers'"
```cmd
# Check if virtual environment is activated
huggingface_env\Scripts\activate
pip install transformers
```

### Error 3: "Kernel died" in Jupyter
```cmd
# Increase memory limit
set PYTORCH_CUDA_ALLOC_CONF=max_split_size_mb:512
jupyter notebook
```

### Error 4: Slow model loading
- **Cause:** Slow network, large models
- **Solution:** Wait or use smaller models (t5-small instead of t5-base)

## 📁 Project Structure

```
E:\try-huggingface-main\
├── huggingface_env\           # Virtual environment (auto-created)
├── notebooks\
│   ├── try-datasets-fixed.ipynb      # Datasets examples
│   └── try-transformers-fixed.ipynb  # Transformers examples
├── requirements.txt           # Package list
├── README.md                 # This guide
└── sample_data.json          # Sample data (auto-created)
```

## 🎯 Main Features

### 📚 Datasets Notebook:
- Load and explore datasets from HuggingFace Hub
- Convert to pandas DataFrame
- Filter and process data
- Save data to JSON/CSV files

### 🤖 Transformers Notebook:
- Text generation with GPT-2
- Sentiment analysis
- Question answering
- Translation (English ↔ French)
- Named Entity Recognition
- Text classification

## 🔄 Quick Commands

**Run everything from scratch:**
```cmd
cd E:\try-huggingface-main
python -m venv huggingface_env
huggingface_env\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m ipykernel install --user --name=huggingface_env
jupyter notebook
```

**Run again after first setup:**
```cmd
cd E:\try-huggingface-main
huggingface_env\Scripts\activate
jupyter notebook
```

## 📞 Support

**If you encounter issues:**
1. Check each step again
2. Ensure virtual environment is activated
3. Check internet connection
4. Try restarting Jupyter Notebook

**Reference resources:**
- [HuggingFace Documentation](https://huggingface.co/docs)
- [Jupyter Notebook Guide](https://jupyter-notebook.readthedocs.io/)
- [Python Virtual Environments](https://docs.python.org/3/tutorial/venv.html)

---

# 🤗 HuggingFace Tutorial - Hướng Dẫn Từng Bước

Dự án này cung cấp các ví dụ thực hành với HuggingFace Datasets và Transformers. Làm theo hướng dẫn từng bước dưới đây để chạy thành công.

## 📋 Yêu cầu hệ thống

- **Python 3.8+** (khuyến nghị Python 3.9 hoặc 3.10)
- **Windows 10/11** hoặc macOS/Linux
- **RAM tối thiểu 4GB** (khuyến nghị 8GB+)
- **Kết nối internet** để tải datasets và models

## 🚀 Hướng Dẫn Chạy Từng Bước

### BƯỚC 1: Kiểm tra Python
```cmd
# Mở Command Prompt (cmd) và kiểm tra Python
python --version
```
**Kết quả mong đợi:** `Python 3.8.x` hoặc cao hơn

**Nếu lỗi "python is not recognized":**
- Tải Python từ: https://www.python.org/downloads/
- Tick chọn "Add Python to PATH" khi cài đặt

### BƯỚC 2: Tạo môi trường ảo
```cmd
# Di chuyển đến thư mục project
cd E:\try-huggingface-main

# Tạo môi trường ảo
python -m venv huggingface_env

# Kích hoạt môi trường ảo
huggingface_env\Scripts\activate
```
**Kết quả mong đợi:** Dòng lệnh hiển thị `(huggingface_env)` ở đầu

### BƯỚC 3: Cập nhật pip
```cmd
# Cập nhật pip để tránh lỗi
python -m pip install --upgrade pip
```
**Kết quả mong đợi:** "Successfully installed pip-xx.x.x"

### BƯỚC 4: Cài đặt dependencies
```cmd
# Cài đặt tất cả packages cần thiết
pip install -r requirements.txt
```

**Nếu gặp lỗi, thử từng bước:**
```cmd
# Bước 4a: Cài đặt packages cơ bản
pip install ipywidgets ipykernel jupyter

# Bước 4b: Cài đặt HuggingFace packages
pip install --only-binary=all transformers datasets huggingface_hub

# Bước 4c: Cài đặt PyTorch
pip install torch sentencepiece
```

### BƯỚC 5: Cài đặt Jupyter kernel
```cmd
# Đăng ký môi trường ảo với Jupyter
python -m ipykernel install --user --name=huggingface_env --display-name="HuggingFace Environment"
```

### BƯỚC 6: Khởi động Jupyter Notebook
```cmd
# Khởi động Jupyter Notebook
jupyter notebook
```
**Kết quả mong đợi:** Trình duyệt tự động mở với giao diện Jupyter

### BƯỚC 7: Chạy notebooks
1. **Trong trình duyệt Jupyter:**
   - Click vào thư mục `notebooks/`
   - Chọn file `try-datasets-fixed.ipynb` hoặc `try-transformers-fixed.ipynb`

2. **Chọn kernel đúng:**
   - Menu: Kernel → Change Kernel → "HuggingFace Environment"

3. **Chạy từng cell:**
   - Nhấn `Shift + Enter` để chạy từng cell
   - Hoặc Menu: Cell → Run All

## 📊 Kiểm tra kết quả

### ✅ Dấu hiệu chạy thành công:
- Không có lỗi màu đỏ
- Models tải thành công
- Datasets hiển thị đúng
- Text generation hoạt động

### ❌ Dấu hiệu có lỗi:
- Lỗi ImportError (thiếu package)
- Lỗi ConnectionError (mạng)
- Lỗi OutOfMemoryError (thiếu RAM)

## 🛠️ Xử Lý Lỗi Thường Gặp

### Lỗi 1: "Failed building wheel for tokenizers"
```cmd
# Giải pháp:
python -m pip install --upgrade pip
pip install --only-binary=all transformers
```

### Lỗi 2: "No module named 'transformers'"
```cmd
# Kiểm tra môi trường ảo đã kích hoạt chưa
huggingface_env\Scripts\activate
pip install transformers
```

### Lỗi 3: "Kernel died" trong Jupyter
```cmd
# Tăng memory limit
set PYTORCH_CUDA_ALLOC_CONF=max_split_size_mb:512
jupyter notebook
```

### Lỗi 4: Models tải chậm
- **Nguyên nhân:** Mạng chậm, models lớn
- **Giải pháp:** Đợi hoặc dùng models nhỏ hơn (t5-small thay vì t5-base)

## 📁 Cấu Trúc Project

```
E:\try-huggingface-main\
├── huggingface_env\           # Môi trường ảo (tự tạo)
├── notebooks\
│   ├── try-datasets-fixed.ipynb      # Thử nghiệm Datasets
│   └── try-transformers-fixed.ipynb  # Thử nghiệm Transformers
├── requirements.txt           # Danh sách packages
├── README.md                 # File hướng dẫn này
└── sample_data.json          # Dữ liệu mẫu (tự tạo)
```

## 🎯 Các Tính Năng Chính

### 📚 Datasets Notebook:
- Tải và khám phá datasets từ HuggingFace Hub
- Chuyển đổi sang pandas DataFrame
- Lọc và xử lý dữ liệu
- Lưu dữ liệu ra file JSON/CSV

### 🤖 Transformers Notebook:
- Text generation với GPT-2
- Sentiment analysis
- Question answering
- Translation (English ↔ French)
- Named Entity Recognition
- Text classification

## 🔄 Lệnh Tắt Tổng Hợp

**Chạy toàn bộ từ đầu:**
```cmd
cd E:\try-huggingface-main
python -m venv huggingface_env
huggingface_env\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m ipykernel install --user --name=huggingface_env
jupyter notebook
```

**Chạy lại sau lần đầu:**
```cmd
cd E:\try-huggingface-main
huggingface_env\Scripts\activate
jupyter notebook
```

## 📞 Hỗ Trợ

**Nếu gặp vấn đề:**
1. Kiểm tra lại từng bước
2. Đảm bảo môi trường ảo đã kích hoạt
3. Kiểm tra kết nối internet
4. Thử restart Jupyter Notebook

**Tài nguyên tham khảo:**
- [HuggingFace Documentation](https://huggingface.co/docs)
- [Jupyter Notebook Guide](https://jupyter-notebook.readthedocs.io/)
- [Python Virtual Environments](https://docs.python.org/3/tutorial/venv.html)