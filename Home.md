# **txpool-viz**

**GitHub Repository**: [txpool-viz](https://github.com/punkhazardlabs/txpool-viz)

- [Approach](#project-approach)
- [Kurtosis Deployment](#kurtosis-setup)
- [Analytical capabilities](#analytics)
- [Final Deliverables](#final-deliverables)
- [Potential Uses](#potential-uses)

## **[Approach](#project-approach)**

The project will produce a dockerized container for kurtosis which will have the following components build into it

1. **Backend (Go-based service)**: Responsible for transaction polling, caching, and persistent storage. It exposes REST APIs for the frontend to consume.

2. **Frontend (UI for transaction visualization)**: A web-based interface that connects to the backend API for real-time transaction insights.

Both components will be built and deployed as **Docker images** and orchestrated using **Kurtosis**, which will handle dependency management and deployment.

### **[Deployment with Kurtosis](#kurtosis-setup)**

A Kurtosis package will be used to automate the deployment of all required services. The package will:

* Pull and configure **Redis** (for caching).

* Pull and configure **PostgreSQL** (for persistent storage).

* Serve the UI by pull and running **txpool-viz**, then exposing its frontend API.

* Allow users to provide their **own YAML configuration** when running the Kurtosis package, enabling flexible deployments.

## 

## **[Deliverables](#deliverables)**

### **Backend (Go Service)**

* ✅ **Transaction Polling** \- Implemented and functional.

* ✅ **Cache Storage (Redis)** \- Implemented for efficient transaction data handling.

* ⏳ **Expose REST API for Frontend** \- In Progress. Required for the UI to fetch and display transaction data.

* 🚧 **Persistent Storage (PostgreSQL)** \- Pending. Will enable long-term data storage and retrieval.

* 🚧 **Dockerization** \- Pending. Will containerize the backend service for easy deployment.


### **Frontend (UI)**

* 🚧 **Build UI** \- Not started. Will provide visual representation of transaction data.

* 🚧 **Integrate API** \- Not started. UI will fetch data from the backend API.


### **txpool-viz containerization**
* 🚧 **Dockerization** \- Not started. Will containerize the app.


### **Deployment Support**

* 🚧 **Support Kurtosis, Ansible, Kubernetes** \- Not started.


## [**Analytical Capabilities Across Execution Clients**](#analytics)

This tool will analyze transaction behavior across different Ethereum clients, focusing on the following key dimensions:

- **Transaction Size** – i.e Compare serialized size across clients  
- **Transaction Type** – i.e Distinguish between legacy, EIP-1559, and access list types  
- **Gas Parameters** – i.e Analyze gas limits, intrinsic gas, and fee configurations  
- **Nonce Ordering** – i.e Track how each client handles out-of-order or conflicting nonces  
- **Signature Validity** – Validate signatures against canonical standards (e.g., EIP-2 compliance)  
- **Address Patterns** – Detect behavioral patterns based on sender/receiver addresses


**Analytical Approach - Testing divergent validation logic**

The aim is to identify behavioral **inconsistencies across clients by:
- **Sending edge-case transactions**
- **Disabling mining** to keep the mempool in focus
- **Polling clients** to inspect mempool contents

### **Deployment**
**Containerization:**
* Write Dockerfiles for the txpool-viz app

**Kurtosis Integration:**
* Create kurtosis.yaml defines service dependencies, ports, and startup commands.
* Validate tool functionality in Kurtosis environments

**Ansible Role:**
* Write an ansible role to configure the environment and launch services
* Validate setup on VMs

**Kubernetes Helm Charts:**
* Create helm charts
* Include manifests
* Validate functionality on Kurbenetes clusters


## [Potential Uses](#potential-uses)

**FOCIL Team Specs**

Update: [FOCIL](https://meetfocil.eth.limo/) is currently at the local devnet stage. This tool will most likely set up the base logic needed to be able to analyze FOCIL features later 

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

