# CVRP Optimization & Routing Web Service

Ứng dụng Web kiến trúc Client-Server (FastAPI + Leaflet + Chart.js + SQLite) mô phỏng, giải và so sánh hiệu năng các thuật toán tối ưu hóa tuyến đường giao hàng có giới hạn tải trọng (**Capacitated Vehicle Routing Problem - CVRP**).

---

## 1. Cấu trúc thư mục

```text
PRJ1/
├── data/
│   ├── CVRPLIB/                        # 91 bộ dữ liệu chuẩn CVRPLIB (.vrp & .sol)
│   └── cvrp.db                         # Cơ sở dữ liệu SQLite (tự khởi tạo khi chạy)
├── experiments/                        # Kết quả thực nghiệm & biểu đồ benchmark
│   ├── exact_results.csv
│   ├── metaheuristic_results.csv
│   ├── benchmark_results.json
│   ├── benchmark_summary.md
│   ├── chart_exact_comparison.png
│   ├── chart_meta_convergence.png
│   └── chart_meta_comparison.png
├── frontend/                           # Giao diện Web (HTML/CSS/JS + Leaflet + Chart.js)
│   ├── index.html
│   ├── style.css
│   └── app.js
├── src/                                # Mã nguồn Backend Python
│   ├── __init__.py
│   ├── main.py                         # FastAPI REST API + WebSocket realtime
│   ├── database.py                     # Tầng SQLite (vehicles, customers, experiments)
│   ├── experiment_pipeline.py          # Pipeline tự động hóa thực nghiệm & sinh biểu đồ
│   └── algorithms/                     # Thư viện thuật toán & parser CVRP
│       ├── __init__.py
│       ├── cvrp_parser.py              # Parser dữ liệu .vrp và .sol
│       ├── backtracking.py             # Thuật toán Quay lui / Nhánh cận
│       ├── dynamic_programming.py      # Thuật toán Quy hoạch động Bitmask
│       ├── simulated_annealing.py      # Thuật toán Luyện kim (SA)
│       └── genetic_algorithm.py        # Thuật toán Di truyền (GA)
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 2. Phân luồng thuật toán (Ngưỡng $N = 15$)

- **$N \le 15$ (Nhóm Chính xác):** `backtracking`, `dynamic_programming`.
- **$N > 15$ (Nhóm Metaheuristic):** `simulated_annealing`, `genetic_algorithm` (hỗ trợ truyền tiến trình realtime qua WebSocket `/ws/solve`).

---

## 3. Cài đặt và Khởi chạy

### Chạy trên máy cá nhân (Local)

```bash
pip install -r requirements.txt
python src/main.py
```

- Giao diện Web: `http://127.0.0.1:8000` (hoặc `/frontend/index.html`)
- Tài liệu API (Swagger UI): `http://127.0.0.1:8000/docs`
- WebSocket realtime: `ws://127.0.0.1:8000/ws/solve`
- Cơ sở dữ liệu SQLite (`data/cvrp.db`): tự động khởi tạo khi chạy `src/main.py` (gồm 4 loại xe mặc định và 2 bộ dữ liệu demo Hà Nội: `Demo-Hanoi-N10`, `Demo-Hanoi-N22`; không yêu cầu mật khẩu/xác thực).

### Triển khai Cloud (Render) & Biến môi trường

- **Demo trực tuyến:** https://prj1-987s.onrender.com/ (Swagger API: https://prj1-987s.onrender.com/docs)
- **Biến môi trường:**
  - `PORT` (tùy chọn, mặc định `8000`): Khi `PORT` được thiết lập (trên Render), server tự động lắng nghe trên `0.0.0.0:$PORT`; khi chạy local không đặt `PORT`, server lắng nghe trên `127.0.0.1:8000`.
- **Start Command trên Render:** `python src/main.py` (hoặc `uvicorn src.main:app --host 0.0.0.0 --port $PORT`).

---

## 4. Chạy Pipeline thực nghiệm

Chạy benchmark tự động trên toàn bộ 91 bộ dữ liệu `CVRPLIB` (`data/CVRPLIB/*.vrp`):

```bash
python -m src.experiment_pipeline --all --threshold-n 15 --meta-runs 1 --output-dir experiments
```

Các tùy chọn dòng lệnh chính:
- `--all`: Chạy trên toàn bộ 91 bộ dữ liệu trong `data/CVRPLIB/`.
- `--instances <tên_file...>`: Chạy riêng một số testcase (ví dụ `E-n13-k4 A-n32-k5`).
- `--threshold-n <int>`: Ngưỡng phân luồng Chính xác / Metaheuristic (mặc định `15`).
- `--meta-runs <int>`: Số lần chạy lặp lại cho mỗi bài toán Metaheuristic (mặc định `1`).
- `--time-limit-bt <float>`: Giới hạn thời gian cho Backtracking (mặc định `None`).
- `--output-dir <dir>`: Thư mục xuất CSV, JSON, Markdown và 3 biểu đồ PNG (mặc định `experiments`).

