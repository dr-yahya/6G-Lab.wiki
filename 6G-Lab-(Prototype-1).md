### **Application Overview**
- **Cloud Platform**: Azure
- **Frontend**: React.js
- **Backend**: FastAPI
- **Database**: PostgreSQL
- **Simulation Engine**: Sionna
- **Objective**: Build a wireless simulation platform that supports 6G network research, integrates Azure-native services, and remains scalable and modular.

---

### **Updated System Architecture**
```plaintext
Users (React.js) <--> Azure Application Gateway <--> FastAPI Backend
                                           |
                     -------------------------------------------------
                     |                                               |
               Simulation Service                              Analytics Service
                     |                                               |
       -----------------------------                          ------------------------------
       |                           |                          |                              |
  Task Queue (Azure Service Bus)   Simulation Workers      Azure Blob Storage         Data Processing
      (Orchestrator)                   (K8s)                     (Results)               (Azure Functions)
```

---

### **1. Frontend**
#### **Framework**: React.js with Material-UI

#### **Features**:
1. **Dashboard**:
   - View past simulations (name, date, status, etc.).
   - Launch new simulations.
2. **Simulation Configurator**:
   - Input parameters (SNR range, modulation scheme, channel models).
3. **Visualization**:
   - Interactive charts for BER, throughput, latency.

#### **Folder Structure**:
```
/src
  /components
    Dashboard.js
    SimulationForm.js
    ResultViewer.js
  /pages
    HomePage.js
    SimulationPage.js
    ResultPage.js
  /utils
    api.js
    helpers.js
```

#### **Azure Integration**:
- Use **Azure API Management** for routing frontend requests to FastAPI.
- Host React app on **Azure Static Web Apps**.

---

### **2. Backend**
#### **Framework**: FastAPI
#### **Deployment**: Azure App Service or Azure Kubernetes Service (AKS)

#### **Features**:
1. **Simulation Service**:
   - Validate simulation parameters.
   - Queue simulation tasks (using Azure Service Bus).
   - Update and retrieve simulation metadata from PostgreSQL.

2. **Analytics Service**:
   - Fetch raw results from Azure Blob Storage.
   - Process and aggregate data.
   - Serve processed results to the frontend.

---

### **3. Simulation Engine**
#### **Framework**: Sionna (TensorFlow-based)
#### **Deployment**: Kubernetes with GPU-enabled nodes (Azure Kubernetes Service)

#### **Workflow**:
1. **Input Parameters**:
   - SNR Range: `[0, 5, 10]`.
   - Modulation Scheme: `QPSK`.
   - Channel Model: `Rayleigh`.

2. **Execution**:
   - Sionna handles wireless communication models (e.g., AWGN channel, MIMO).
   - Output metrics (e.g., BER, latency) are generated.

3. **Output Storage**:
   - Results are stored in Azure Blob Storage.
   - Metadata is updated in PostgreSQL.

#### **Code Example**:
```python
from sionna.channel import AWGN
import tensorflow as tf

def run_simulation(snr_range, modulation):
    # Initialize channel
    channel = AWGN()
    results = {}

    for snr in snr_range:
        # Simulate transmission
        tx_signal = tf.random.uniform((100,), minval=0, maxval=2, dtype=tf.int32)
        rx_signal = channel(tx_signal, snr)

        # Calculate BER
        ber = tf.reduce_mean(tf.cast(tx_signal != rx_signal, tf.float32))
        results[snr] = float(ber)

    return results
```

---

### **4. Database**
#### **Technology**: PostgreSQL (Azure Database for PostgreSQL)

#### **Schema**:
```plaintext
Simulations Table:
- id: UUID (Primary Key)
- name: Simulation name
- parameters: JSON (SNR range, modulation, etc.)
- status: Enum ('pending', 'running', 'completed')
- results_url: String (Azure Blob Storage URL)
- created_at: Timestamp
```

#### **Integration**:
- Use **SQLAlchemy** for ORM in FastAPI.

#### **Example Code**:
```python
from sqlalchemy import Column, String, JSON, Enum, DateTime
from database import Base

class Simulation(Base):
    __tablename__ = "simulations"

    id = Column(String, primary_key=True)
    name = Column(String, nullable=False)
    parameters = Column(JSON, nullable=False)
    status = Column(Enum("pending", "running", "completed", name="status_enum"))
    results_url = Column(String, nullable=True)
    created_at = Column(DateTime, default=datetime.utcnow)
```

---

### **5. Task Queue**
#### **Technology**: Azure Service Bus
#### **Purpose**:
- Decouple task scheduling from execution.
- Allow asynchronous simulation processing.

#### **Integration**:
- Use `azure-servicebus` Python library to interact with Service Bus.

#### **Example Code**:
```python
from azure.servicebus import ServiceBusClient, ServiceBusMessage

connection_str = "your-service-bus-connection-string"
queue_name = "simulation-tasks"

def enqueue_simulation_task(task_data):
    with ServiceBusClient.from_connection_string(connection_str) as client:
        with client.get_queue_sender(queue_name) as sender:
            message = ServiceBusMessage(task_data)
            sender.send_messages(message)
```

---

### **6. Storage**
#### **Technology**: Azure Blob Storage
#### **Purpose**:
- Store raw simulation results (e.g., BER values, throughput metrics).

#### **Integration**:
- Use `azure-storage-blob` Python library for file management.

#### **Example Code**:
```python
from azure.storage.blob import BlobServiceClient

blob_service_client = BlobServiceClient.from_connection_string("your-blob-storage-connection-string")
container_name = "simulation-results"

def upload_results(file_name, data):
    blob_client = blob_service_client.get_blob_client(container=container_name, blob=file_name)
    blob_client.upload_blob(data)
```

---

### **7. Monitoring**
#### **Tools**:
- **Azure Monitor**:
  - Track resource usage (e.g., CPU, memory).
- **Application Insights**:
  - Log API calls and simulation worker performance.

---

### **8. Deployment**
#### **Frontend**:
1. Build React app: `npm run build`.
2. Deploy to **Azure Static Web Apps**.

#### **Backend**:
1. Containerize using Docker:
   ```dockerfile
   FROM python:3.9
   WORKDIR /app
   COPY requirements.txt .
   RUN pip install -r requirements.txt
   COPY . .
   CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
   ```
2. Deploy container to **Azure App Service** or **AKS**.

#### **Database**:
- Set up **Azure Database for PostgreSQL**.

#### **Simulation Engine**:
- Deploy workers on **AKS** with GPU-enabled nodes.

---

### **9. End-to-End Workflow**
1. **User Input**:
   - User submits simulation parameters via the React UI.
   - Frontend sends a POST request to the backend.

2. **Task Scheduling**:
   - Backend validates input and pushes the task to Azure Service Bus.

3. **Simulation Execution**:
   - Workers fetch tasks, run simulations using Sionna, and store results in Azure Blob Storage.

4. **Result Retrieval**:
   - Backend fetches results from Blob Storage and sends them to the frontend.
   - User views results on the dashboard.

---

### **10. Example API Contracts**
#### **Simulation API**:
- **POST** `/simulations`
  - Request:
    ```json
    {
      "name": "Example Simulation",
      "parameters": {
        "snr_range": [0, 10, 20],
        "modulation": "QPSK",
        "channel_model": "Rayleigh"
      }
    }
    ```
  - Response:
    ```json
    {
      "id": "12345",
      "status": "pending"
    }
    ```

- **GET** `/simulations/{id}`
  - Response:
    ```json
    {
      "id": "12345",
      "name": "Example Simulation",
      "status": "completed",
      "results_url": "https://blobstorage/simulation-12345.json"
    }
    ```