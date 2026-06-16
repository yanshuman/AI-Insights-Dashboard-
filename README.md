---

## Features

- Real-time prediction feed polling every 5 seconds via RxJS
- Reusable Chart.js components (Line, Bar, Heatmap)
- Live model metrics — Accuracy, F1-Score, Precision, Recall, ROC-AUC
- HTTP Interceptor for auth headers and global error handling
- Lazy loaded Angular feature modules for fast page load
- FastAPI ML inference endpoint with PyTorch LSTM model
- Responsive design across all screen sizes

---

## Getting Started

### Prerequisites

Make sure you have these installed:

- Node.js v18+
- Python 3.9+
- Angular CLI (`npm install -g @angular/cli`)

---

### Installation

#### 1. Clone the repository

```bash
git clone https://github.com/yanshuman/ai-insights-dashboard.git
cd ai-insights-dashboard
```

#### 2. Setup Angular Frontend

```bash
cd frontend
npm install
```

#### 3. Setup Node.js Backend

```bash
cd ../backend/node-server
npm install
```

#### 4. Setup Python ML Service

```bash
cd ../ml-service
python -m venv venv

# Windows
venv\Scripts\activate

# Linux / Mac
source venv/bin/activate

pip install -r requirements.txt
```

---

### Running the Project

Open 3 terminals and run each service:

**Terminal 1 — Angular Frontend**
```bash
cd frontend
ng serve
# http://localhost:4200
```

**Terminal 2 — Node.js API**
```bash
cd backend/node-server
npm run dev
# http://localhost:3000
```

**Terminal 3 — Python FastAPI**
```bash
cd backend/ml-service
source venv/bin/activate
uvicorn main:app --reload --port 8000
# http://localhost:8000
# Swagger docs: http://localhost:8000/docs
```

---

## API Endpoints

### Node.js Server (port 3000)

| Method | Endpoint           | Description               |
|--------|--------------------|---------------------------|
| GET    | /api/predictions   | Get latest predictions    |
| GET    | /api/metrics       | Get model performance metrics |

### FastAPI ML Service (port 8000)

| Method | Endpoint   | Description                    |
|--------|------------|--------------------------------|
| GET    | /          | Health check                   |
| POST   | /predict   | Run inference on input features|

**Example POST /predict request:**
```json
{
  "features": [0.1, 0.5, 0.3, 0.9, 0.2, 0.7, 0.4, 0.8]
}
```

**Response:**
```json
{
  "prediction": "VPN",
  "confidence": 0.91,
  "all_probs": {
    "Non-Tor": 0.03,
    "VPN":     0.91,
    "Tor":     0.04,
    "Non-VPN": 0.02
  }
}
```

---

## ML Model

The ML inference service uses the LSTM-based network traffic classifier
trained to classify traffic into four categories:

- Non-Tor
- VPN
- Tor
- Non-VPN

Achieved **94%+ classification accuracy** on the test set.

More details: [Network Traffic Classification Project](https://github.com/yanshuman)

---

## Performance Highlights

- 40% reduction in chart integration time via reusable Angular components
- 30% improvement in page load time via lazy loading + HTTP caching
- Sub-200ms API response latency with FastAPI async endpoints
- Real-time updates via RxJS polling every 5 seconds

---

## Author

**Anshuman Singh Yadav**
- Email: yanshuman2002@gmail.com
- LinkedIn: [linkedin.com/in/anshuman-singh-yadav-28a8b718b](https://linkedin.com/in/anshuman-singh-yadav-28a8b718b)
- GitHub: [github.com/yanshuman](https://github.com/yanshuman)

---

## License

This project is open source and available under the
[MIT License](LICENSE).
