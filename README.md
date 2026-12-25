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

```bash
pip install -r requirements.txt
python src/main.py
```

Truy cập giao diện Web tại: `http://127.0.0.1:8000` (hoặc tài liệu Swagger API tại `http://127.0.0.1:8000/docs`) hoặc truy cập trang web https://prj1-987s.onrender.com/ demo nhanh 
---

## 4. Chạy Pipeline thực nghiệm

```bash
python -m src.experiment_pipeline --all --threshold-n 15
```
