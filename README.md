# CS2205 – Phương pháp luận Nghiên cứu Khoa học

**PHÁT HIỆN VÀ PHÂN LOẠI TỰ ĐỘNG LỖI MÃ NGUỒN LƯỢNG TỬ BẰNG MÔ HÌNH HỌC SÂU KẾT HỢP KỸ THUẬT ĐỘT BIẾN MẠCH**

*Automated Bug Detection and Classification in Quantum Programs Using Deep Code Representations and Mutation-Augmented Learning*

---

## Thông tin môn học & Học viên

| Hạng mục | Chi tiết |
| :--- | :--- |
| **Môn học** | `CS2205` – Phương pháp luận Nghiên cứu Khoa học |
| **Lớp** | `CS2205.AUG2026` |
| **Giảng viên hướng dẫn** | PGS.TS. Lê Đình Duy |
| **Đơn vị** | Trường Đại học Công nghệ Thông tin – ĐHQG-HCM (UIT, VNU-HCMC) |
| **Học viên thực hiện** | Võ Anh Kiệt (MSHV: `26848109`) |
| **Email** | [26848109@grad.uit.edu.vn](mailto:26848109@grad.uit.edu.vn) / [anhkiet1227@gmail.com](mailto:anhkiet1227@gmail.com) |
| **Video báo cáo (YouTube)** | [https://youtu.be/PKb53kcgoDk](https://youtu.be/PKb53kcgoDk) |

---

## Tài liệu báo cáo (Deliverables)

| Tài liệu | Bản PDF | Bản nguồn (DOCX / PPTX) |
| :--- | :--- | :--- |
| **Đề cương nghiên cứu** | [Xem / Tải Doc.pdf](./Ki%E1%BB%87t%20V%C3%B5%20Anh%20-%20CS2205.AUG2026.DeCuong.FinalReport.Doc.pdf) | [Tải Doc.docx](./Ki%E1%BB%87t%20V%C3%B5%20Anh%20-%20CS2205.AUG2026.DeCuong.FinalReport.Doc.docx) |
| **Slide trình bày** | [Xem / Tải Slide.pdf](./Ki%E1%BB%87t%20V%C3%B5%20Anh%20-%20CS2205.AUG2026.DeCuong.FinalReport.Slide.pdf) | [Tải Slide.pptx](./Ki%E1%BB%87t%20V%C3%B5%20Anh%20-%20CS2205.AUG2026.DeCuong.FinalReport.Slide.pptx) |
| **Poster khoa học** | [Xem / Tải Poster.pdf](./Ki%E1%BB%87t%20V%C3%B5%20Anh%20-%20CS2205.AUG2026.DeCuong.FinalReport.Poster.pdf) | [Tải Poster.pptx](./Ki%E1%BB%87t%20V%C3%B5%20Anh%20-%20CS2205.AUG2026.DeCuong.FinalReport.Poster.pptx) |
| **Video báo cáo (tối đa 5 phút)** | [YouTube – https://youtu.be/PKb53kcgoDk](https://youtu.be/PKb53kcgoDk) | — |

---

## Tổng quan đề tài

Chương trình lượng tử viết bằng **IBM Qiskit** vận hành dựa trên chồng chập, vướng víu và sự sụp đổ trạng thái khi đo; nhiều lỗi ngữ nghĩa tinh vi không gây lỗi cú pháp lúc biên dịch nhưng làm sai lệch hoàn toàn phân phối xác suất đầu ra [1]. Trong thực tế, kiểm thử động bị giới hạn bởi bùng nổ không gian trạng thái `2^n` và nhiễu phần cứng; phân tích tĩnh dựa trên luật viết tay như `QChecker` [2] dễ bỏ sót lỗi ngữ nghĩa đa dòng và nhạy cảm với thay đổi API; còn các bộ dữ liệu lỗi thực tế có nhãn (`Bugs4Q` [3], `Bugs4Q-Robust` [4], `QBench` [5]) vẫn có quy mô nhỏ để huấn luyện trực tiếp mô hình học sâu.

Đề tài đề xuất hướng tiếp cận **học tăng cường dữ liệu bằng đột biến mạch (Mutation-Augmented Learning)** kết hợp biểu diễn mã nguồn sâu nhằm phát hiện và phân loại tự động lỗi mã nguồn Qiskit ở mức phân tích tĩnh.

### Bài toán (Input / Output)

- **Input:** Mã nguồn Python sử dụng IBM Qiskit ở mức script hoặc hàm định nghĩa mạch lượng tử.
- **Output:**
  1. Dự đoán nhị phân (`Clean` / `Buggy`).
  2. Phân loại theo **6 nhóm lỗi lượng tử đặc thù**: `Gate`, `Measurement`, `Initialization`, `Parameter`, `Register/Index`, `Circuit/QASM Structure`.
  3. Gợi ý vùng mã nghi ngờ.

### Mục tiêu nghiên cứu

1. **Mục tiêu 1 – Xây dựng tập dữ liệu:** Xây dựng quy trình tự động sinh tập dữ liệu lỗi mã nguồn Qiskit có nhãn phân loại rõ ràng theo 6 nhóm lỗi lượng tử dựa trên `Muskit`, `QMutPy` và biến đổi AST từ nguồn mã sạch `MQT Bench` và `Qiskit HumanEval`, kèm cơ chế lọc mẫu tương đương.
2. **Mục tiêu 2 – Mô hình học sâu gọn nhẹ:** Thiết kế, tinh chỉnh và so sánh hiệu năng giữa mô hình ngôn ngữ mã nguồn (`CodeBERT`, `GraphCodeBERT` tích hợp luồng dữ liệu DFG) và mô hình mạng nơ-ron đồ thị (`AST-GNN`) cho hai tác vụ phát hiện nhị phân và phân loại nhóm lỗi, tối ưu bộ nhớ FP16 trên GPU RTX 3050 6GB.
3. **Mục tiêu 3 – Đánh giá thực tế & công cụ:** Đánh giá thực chứng khả năng chuyển giao tri thức từ lỗi đột biến sang lỗi thực tế trên `Bugs4Q-Robust` và `QBench (ScriptTrack)`, đối chiếu với `QChecker` và `XGBoost`, đồng thời đóng gói công cụ nguyên mẫu CLI phục vụ rà soát mã cục bộ.

### Quy trình 4 pha

- **Pha 1 – Thu thập mã sạch & Sinh dữ liệu đột biến:** Thu thập mạch chuẩn từ `MQT Bench` [8] và `Qiskit HumanEval` [9]; áp dụng `Muskit` [6], `QMutPy` [7] và các toán tử đột biến AST tương ứng 6 nhóm lỗi; lọc mẫu trùng lặp, lỗi cú pháp sơ đẳng và `equivalent mutants` để tạo **5.000–15.000 mẫu** có nhãn.
- **Pha 2 – Chia tập & Biểu diễn mã nguồn:** Chia Train/Validation theo nhóm thuật toán (*Algorithm-Grouped Split*) để chống rò rỉ dữ liệu; triển khai hai nhánh biểu diễn:
  - *Nhánh A (Chuỗi + Luồng dữ liệu):* Token Qiskit + đồ thị luồng dữ liệu (DFG) cho `CodeBERT` [10] và `GraphCodeBERT` [11].
  - *Nhánh B (Đồ thị cấu trúc):* Cây cú pháp trừu tượng (AST) kết hợp cạnh CFG/DFG cho `AST-GNN` (`GCN`/`GAT`/`GIN`) [12].
- **Pha 3 – Huấn luyện tối ưu:** Xử lý mất cân bằng lớp bằng `Focal Loss` hoặc `Class Weights`, kết hợp *Mixed Precision (FP16)* và *Gradient Accumulation* để huấn luyện ổn định trên GPU tầm trung RTX 3050 6GB VRAM.
- **Pha 4 – Kiểm chứng thực tế & Đóng gói CLI:** Đánh giá *zero-shot* và *few-shot* trên `Bugs4Q-Robust` [4] và `QBench (ScriptTrack)` [5], đối chiếu `QChecker` [2] và `XGBoost`, đồng thời đóng gói công cụ dòng lệnh (CLI) quét tĩnh cục bộ.

### Khung câu hỏi nghiên cứu (RQ1–RQ4)

| Câu hỏi (RQ) | Mục đích kiểm chứng | Tập dữ liệu & Đối chứng | Độ đo đánh giá |
| :--- | :--- | :--- | :--- |
| **RQ1: Hiệu quả phát hiện** | So sánh `CodeBERT`, `GraphCodeBERT`, `AST-GNN` và `XGBoost` | Validation từ dữ liệu đột biến (`MQT Bench` + `HumanEval`) | Precision, Recall, Macro/Weighted F1, ROC-AUC |
| **RQ2: Tổng quát hóa thực tế** | Kiểm chứng khả năng *Mutant-to-Real* so với luật cứng | `Bugs4Q-Robust`, `QBench`; đối chiếu `QChecker` | Detection Rate (Recall), False Positive Rate, F1 |
| **RQ3: Nghiên cứu triệt tiêu** | Đo đóng góp của DFG/AST và từng nhóm toán tử đột biến | `CodeBERT` vs `GraphCodeBERT`; lược bỏ nhóm đột biến | Chênh lệch F1-score theo từng nhóm lỗi |
| **RQ4: Hiệu năng hệ thống** | Đánh giá tính khả thi tích hợp quy trình phát triển cục bộ | Đo trực tiếp trên RTX 3050 6GB & CPU | Thời gian suy luận (ms/file), VRAM, thời gian huấn luyện |

### Kết quả mong đợi

- **Dữ liệu và quy trình tái lập:** Bộ dữ liệu đột biến mã nguồn Qiskit (5.000–15.000 mẫu) được gán nhãn chuẩn hóa theo 6 nhóm lỗi lượng tử cùng kịch bản sinh dữ liệu tự động có khả năng tái lập.
- **Kết quả thực nghiệm định lượng:** Bảng đối sánh trả lời RQ1–RQ4 giữa `CodeBERT`, `GraphCodeBERT`, `AST-GNN`, `XGBoost` và `QChecker` trên cả tập đột biến lẫn lỗi thực tế (`Bugs4Q-Robust`, `QBench`), kèm nghiên cứu triệt tiêu (*Ablation*) và phân tích trường hợp dự đoán sai.
- **Ứng dụng và hướng mở rộng:** Công cụ nguyên mẫu dạng CLI chạy cục bộ trong vài mili-giây trên mỗi tệp Qiskit cùng mã nguồn công khai trên GitHub, làm nền tảng kết hợp LLM sửa lỗi hoặc kiểm chứng hình thức (`Z3`/`Lean`) ở giai đoạn sau.

---

## Cấu trúc thư mục

```text
.
├── .gitignore
├── LICENSE
├── README.md
├── Kiệt Võ Anh - CS2205.AUG2026.DeCuong.FinalReport.Doc.docx
├── Kiệt Võ Anh - CS2205.AUG2026.DeCuong.FinalReport.Doc.pdf
├── Kiệt Võ Anh - CS2205.AUG2026.DeCuong.FinalReport.Poster.pdf
├── Kiệt Võ Anh - CS2205.AUG2026.DeCuong.FinalReport.Poster.pptx
├── Kiệt Võ Anh - CS2205.AUG2026.DeCuong.FinalReport.Slide.pdf
└── Kiệt Võ Anh - CS2205.AUG2026.DeCuong.FinalReport.Slide.pptx
```

---

## Tài liệu tham khảo (Định dạng DBLP)

1. `[1].` Matteo Paltenghi, Michael Pradel: Bugs in Quantum computing platforms: an empirical study. *Proc. ACM Program. Lang.* 6(OOPSLA1): 1-27 (2022)
2. `[2].` Pengzhan Zhao, Xiongfei Wu, Zhuo Li, Jianjun Zhao: QChecker: Detecting Bugs in Quantum Programs via Static Analysis. *Q-SE@ICSE* 2023: 50-57
3. `[3].` Pengzhan Zhao, Zhongtao Miao, Shuhan Lan, Jianjun Zhao: Bugs4Q: A benchmark of existing bugs to enable controlled testing and debugging studies for quantum programs. *J. Syst. Softw.* 205: 111805 (2023)
4. `[4].` Haruto Ohto, Yuta Ishimoto, Shinsuke Matsumoto, Shinji Kusumoto: On the Reproducibility of Quantum Software Defect Datasets: A Case Study of Bugs4Q. *CoRR* abs/2606.27124 (2026)
5. `[5].` Tingting Li, Jiongchi Yu, Zhikang Fan, Junqing Wang, Yao Zhai, Shenglong Zhang, Yu Peng, Yuhan Chen, Junyu Chen, Fanqi Kong, Zhaoxuan Li, Xiaofei Yue, Ziming Zhao, Jianwei Yin: Towards Quantum Program Bug Datasets and Benchmarking. *KDD* 2026
6. `[6].` Eñaut Mendiluze, Shaukat Ali, Paolo Arcaini, Tao Yue: Muskit: A Mutation Analysis Tool for Quantum Software Testing. *ASE* 2021: 1266-1270
7. `[7].` Daniel Fortunato, José Campos, Rui Abreu: QMutPy: a mutation testing tool for Quantum algorithms and applications in Qiskit. *ISSTA* 2022: 797-800
8. `[8].` Nils Quetschlich, Lukas Burgholzer, Robert Wille: MQT Bench: Benchmarking Software and Design Automation Tools for Quantum Computing. *Quantum* 7: 1062 (2023)
9. `[9].` Sanjay Vishwakarma, Francis Harkins, Siddharth Golecha, Vishal Sharathchandra Bajpe, Nicolas Dupuis, Luca Buratti, David Kremer, Ismael Faro, Ruchir Puri, Juan Cruz-Benito: Qiskit HumanEval: An Evaluation Benchmark for Quantum Code Generative Models. *QCE* 2024: 1169-1176
10. `[10].` Zhangyin Feng, Daya Guo, Duyu Tang, Nan Duan, Xiaocheng Feng, Ming Gong, Linjun Shou, Bing Qin, Ting Liu, Daxin Jiang, Ming Zhou: CodeBERT: A Pre-Trained Model for Programming and Natural Languages. *Findings of EMNLP* 2020: 1536-1547
11. `[11].` Daya Guo, Shuo Ren, Shuai Lu, Zhangyin Feng, Duyu Tang, Shujie Liu, Long Zhou, Nan Duan, Alexey Svyatkovskiy, Shengyu Fu, Michele Tufano, Shao Kun Deng, Colin Clement, Dawn Drain, Neel Sundaresan, Jian Yin, Daxin Jiang, Ming Zhou: GraphCodeBERT: Pre-training Code Representations with Data Flow. *ICLR* 2021
12. `[12].` Yaqin Zhou, Shangqing Liu, Jingkai Siow, Xiaoning Du, Yang Liu: Devign: Effective Vulnerability Identification by Learning Comprehensive Program Semantics via Graph Neural Networks. *NeurIPS* 2019: 10197-10207

---

## Giấy phép

Phát hành theo giấy phép [MIT License](./LICENSE) – Copyright (c) 2026 Võ Anh Kiệt.
