# **txpool-viz**

**GitHub Repository**: [txpool-viz](https://github.com/punkhazardlabs/txpool-viz)

## **Development Approach**

The project consists of two main components:

1. **Backend (Go-based service)**: Responsible for transaction polling, caching, and persistent storage. It exposes REST APIs for the frontend to consume.

2. **Frontend (UI for transaction visualization)**: A web-based interface that connects to the backend API for real-time transaction insights.

Both components will be built and deployed as **Docker images** and orchestrated using **Kurtosis**, which will handle dependency management and deployment.

### **Deployment with Kurtosis**

A Kurtosis package will be used to automate the deployment of all required services. The package will:

* Pull and configure **Redis** (for caching).

* Pull and configure **PostgreSQL** (for persistent storage).

* Pull and run **txpool-viz (backend)**, exposing its API.

* Pull and run **txpool-viz-ui (frontend)**, connecting it to the backend API.

* Serve the UI and expose the frontend URL for easy access.

* Allow users to provide their **own YAML configuration** when running the Kurtosis package, enabling flexible deployments.

## 

## **Progress Breakdown**

### **Backend (Go Service)**

* ✅ **Transaction Polling** \- Implemented and functional.

* ✅ **Cache Storage (Redis)** \- Implemented for efficient transaction data handling.

* ⏳ **Persistent Storage (PostgreSQL)** \- Pending. Will enable long-term data storage and retrieval.

* 🔄 **Expose REST API for Frontend** \- In Progress. Required for the UI to fetch and display transaction data.

* 🚧 **Dockerization** \- Not started. Will containerize the backend service for easy deployment.

### **Frontend (UI)**

* 🚧 **Build UI** \- Not started. Will provide visual representation of transaction data.

* 🚧 **Integrate API** \- Not started. UI will fetch data from the backend API.

* 🚧 **Dockerization** \- Not started. Will containerize the frontend for easy deployment.

### **Kurtosis Package**

* 🚧 **Pull Image Dependencies** \- Not started. Will include Redis and PostgreSQL setup.

* 🚧 **Pull Backend and Frontend, Connect Services, Provide Visualizer URL** \- Not started. Will set up the complete deployment pipeline.

## **Next Steps**

### **Backend Priorities**

1. Complete **PostgreSQL integration** for persistent transaction storage.

2. Finalize **REST API endpoints** and ensure proper documentation.

3. Dockerize the backend service and push the image to a registry.

### **Frontend Priorities**

1. Design and develop the UI to visualize transaction data.

2. Integrate the API to fetch live transaction updates.

3. Dockerize the frontend service and push the image to a registry.

### **Kurtosis Deployment**

1. Write the **Kurtosis star file** to manage service orchestration.

2. Define **configuration options** for users via YAML input.

3. Test end-to-end deployment with all components.

