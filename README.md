# 📚 Nghiên cứu phương pháp mới trong học máy

Nghiên cứu sử dụng mô hình Transformer để phát hiện tin giả với độ chính xác cao vượt trội so với các phương pháp truyền thống.

---

## 📌 Mục lục

- [📚 Nghiên cứu phương pháp mới trong lĩnh vực học máy](#-nghiên-cứu-phương-pháp-mới-trong-lĩnh-vực-học-máy)
  - [📌 Mục lục](#-mục-lục)
  - [🚀 Tổng quan dự án](#-tổng-quan-dự-án)
  - [📰 Phát hiện Tin Giả sử dụng Mô hình BERT Tùy chỉnh](#-phát-hiện-tin-giả-sử-dụng-mô-hình-bert-tùy-chỉnh)
  - [📊 Kết quả](#-kết-quả)
    - [✅ Hiệu suất mô hình](#-hiệu-suất-mô-hình)
  - [🔍 So sánh với các mô hình khác](#-so-sánh-với-các-mô-hình-khác)
  - [🔮 Định hướng phát triển](#-định-hướng-phát-triển)
  - [🛠️ Cài đặt và Chạy Model](#️-cài-đặt-và-chạy-model)
    - [⚙️ Bước 1: Cài đặt môi trường](#️-bước-1-cài-đặt-môi-trường)
    - [▶️ Bước 2: Chạy mô hình](#️-bước-2-chạy-mô-hình)
  - [📁 Cấu trúc thư mục](#-cấu-trúc-thư-mục)

---

## 🚀 Tổng quan dự án

Dự án này nhằm nghiên cứu và phát triển một mô hình học sâu có khả năng phân loại tin tức thành thật hoặc giả mạo. Mô hình chính là một **Custom BERT với cấu trúc Transformer thuần tuý**, sử dụng **Multi-head Self-Attention**, embeddings vị trí và cơ chế feed-forward mở rộng.

Mục tiêu:
- Phân loại tin giả và tin thật với độ chính xác cao. 
- So sánh hiệu quả với các mô hình truyền thống (Logistic Regression, SVM, Random Forest,...).
--- 

## 📰 Phát hiện Tin Giả sử dụng Mô hình BERT Tùy chỉnh

Dự án này triển khai một hệ thống phát hiện tin giả mạnh mẽ dựa trên mô hình **BERT tùy chỉnh**. Mô hình đạt độ chính xác gần như tuyệt đối trên cả dữ liệu huấn luyện và kiểm thử, vượt trội so với nhiều mô hình học máy truyền thống.

---

## 📊 Kết quả

### ✅ Hiệu suất mô hình

| Tập dữ liệu | Accuracy | Precision | Recall | F1-Score |
|-------------|----------|-----------|--------|----------|
| **Huấn luyện** | 100%   | ≈100%     | ≈100%  | ≈100%    |
| **Kiểm thử**   | 99.92%   | ≈100%     | ≈100%  | ≈100%    |

- Mô hình thể hiện **khả năng tổng quát hóa rất tốt** trên dữ liệu chưa từng thấy.
- **Tỷ lệ phân loại sai cực kỳ thấp**.
- Phù hợp để triển khai trong các hệ thống thực tế.

---

## 🔍 So sánh với các mô hình khác

| Mô hình                 | Accuracy | Precision | Recall | F1-Score |
|-------------------------|----------|-----------|--------|----------|
| Logistic Regression     | 99.12%   | 99.14%    | 99.08% | 99.10%   |
| Random Forest           | 99.27%   | 99.18%    | 99.01% | 99.47%   |
| TF-IDF + SVM            | 92.48%   | 92.52%    | 91.83% | 90.04%   |
| CountVectorizer + SVM   | 99.57%   | 99.45%    | 99.67% | 99.56%   |
| **My model** | **99.92%** | **≈100%** | **≈100%** | **≈100%** |

📌 Mô hình BERT tùy chỉnh vượt trội hoàn toàn cả về độ chính xác và độ ổn định so với các mô hình truyền thống.

---

## 🔮 Định hướng phát triển

- Tích hợp các mô hình **BERT gốc** và nghiên cứu chiến lược fine-tuning sâu hơn.
- Thử nghiệm các biến thể nhẹ hoặc mô hình xử lý văn bản dài:
  - DistilBERT
  - RoBERTa
  - Longformer
- Áp dụng kỹ thuật **Data Augmentation** để mở rộng dữ liệu.
- Hỗ trợ **phát hiện tin giả đa ngôn ngữ**.
- Xây dựng **ứng dụng web demo** cho phép người dùng kiểm tra mô hình trực tiếp.

--- 

## 🛠️ Cài đặt và Chạy Model 

### ⚙️ Bước 1: Cài đặt môi trường

Trước tiên, cài đặt các thư viện cần thiết bằng lệnh sau: pip install -r requirements.txt 

### ▶️ Bước 2: Chạy mô hình 
Sau khi cài đặt xong, bạn có thể chạy mô hình bằng cách mở notebook : 
- ✅ **⚠️ Lưu ý quan trọng :**  
  - File trọng số mô hình đã huấn luyện sẵn:
  - `bert_model_best_main.pth` — *Lưu trọng số tốt nhất của mô hình sau khi huấn luyện.*

## 📁 Cấu trúc thư mục

```bash
📦project-root/
├── 📜 Model_Main.ipynb              
├── 📊 Data/
│   ├── Fake.csv
│   └── True.csv
├── 📜 requirement.txt
├── 📜 bert_model_best_main.pth
├── 📄 Report_Machine_Learning.pdf
└── 📄 README.md

