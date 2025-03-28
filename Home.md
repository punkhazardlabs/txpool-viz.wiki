# **txpool-viz**

**GitHub Repository**: [txpool-viz](https://github.com/punkhazardlabs/txpool-viz)

## **Approach**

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

* ✅ **Expose REST API for Frontend** \- In Progress. Required for the UI to fetch and display transaction data.

* ⏳ **Dockerization** \- Pending. Will containerize the backend service for easy deployment.

### **Frontend (UI)**

* 🚧 **Build UI** \- Not started. Will provide visual representation of transaction data.

* 🚧 **Integrate API** \- Not started. UI will fetch data from the backend API.

* 🚧 **Dockerization** \- Not started. Will containerize the frontend for easy deployment.

### **Kurtosis Package**

* 🚧 **Pull Image Dependencies** \- Not started. Will include Redis and PostgreSQL setup.

* 🚧 **Pull Backend and Frontend, Connect Services, Provide Visualizer URL** \- Not started. Will set up the complete deployment pipeline.

## 

## 

## 

## **Next Steps**

### **Backend Priorities**

1. Complete **PostgreSQL integration** for persistent transaction storage.

2. Dockerize the backend service and push the image to a registry.

### **Frontend Priorities**

1. Design and develop the UI to visualize transaction data.

2. Integrate the API to fetch live transaction updates.

3. Dockerize the frontend service and push the image to a registry.

### **Kurtosis Deployment**

1. Write the **Kurtosis star file** to manage service orchestration.

2. Define **configuration options** for users via YAML input.

3. Test end-to-end deployment with all components.

---

**FOCIL Team Specs**

1. **Tracks Pending Transactions**

   * Shows **how long transactions have been pending** in the mempool.

   * Displays transaction **priority fees** and other characteristics that influence inclusion.

2. **Analyzes Client-Specific Inclusion Rules**

   * Checks if transactions are included based on **rules set by the client**.

   * Verifies whether nodes **running specific clients** follow those rules when signing transactions into blocks.

3. **Visualizes Inclusion Lists**

   * Displays all transactions **per slot** that were supposed to be included.

   * Captures transaction **characteristics** in the inclusion list.

4. **Compares Expected vs. Actual Inclusion**

   * Compare **what was in the inclusion list** vs. **what actually made it into the final payload**.

### **Possible Use Cases:**

* **Detect client-specific biases** in transaction selection.

* **Analyze fairness in transaction inclusion** (e.g., MEV-related behaviors).

* **Debugging and optimization** for Ethereum clients.

---

**REFERENCES**

[**Ethereum Improvement ProposalsEIP-7805: Fork-choice enforced Inclusion Lists (FOCIL)**](https://eips.ethereum.org/EIPS/eip-7805)**​**

[**Beacon Chain FOCIL changes**](https://github.com/ethereum/consensus-specs/blob/e678deb772fe83edd1ea54cb6d2c1e4b1e45cec6/specs/_features/eip7805/beacon-chain.md)

