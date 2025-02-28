# Features & Roadmap

## Current Features

_(No features implemented yet)_

---

## Coming Soon

### **1. Proxy-Chain Enhancements (`proxy-chain-router` Library)**
- **Declarative Routing Configuration**: Define proxy routing rules via a config file or environment variables.
- **Dynamic Routing Logic**: Support for programmatic proxy selection based on request parameters.
- **Basic Concurrency Control**: Prevent overloading a single proxy by limiting simultaneous requests.
- **Failover Handling**: Automatically switch to alternate proxies when one becomes unresponsive.
- **Proxy-Chain Integration**: Ensure that when using `proxy-chain-router` as a library, users can still access and configure the underlying `proxy-chain` tool.

### **2. Observability & Debugging**
- **Event Hooks**: Capture `onRequestStart`, `onRequestEnd`, `onRequestError`, etc.
- **Basic Logging**: Track request success rates and error counts for debugging.

### **3. Containerized Deployment (Docker)**
- **Docker Image**: Simplifies deployment without requiring a local Node.js setup.
- **Environment-Based Configuration**: Set routing rules via env variables.
- **Config File Support**: Optionally mount a JSON configuration file for customization.

### **4. API Interface for Dynamic Configuration**
- **REST API for Live Configuration Updates**: Modify routing rules and settings without restarting the container.
- **Status Endpoint**: Retrieve real-time proxy performance and health metrics.
- **Authentication & Rate Limiting**: Ensure safe, controlled access to live configurations.

---

## Long-Term Plans

### **1. Advanced Routing Capabilities**
- **Geolocation-Based Routing**: Choose proxies based on target website region.
- **Load-Aware Routing**: Adjust routing dynamically based on proxy health.
- **IP Rotation Strategies**: Distribute requests across multiple proxies to avoid detection.
- **Feature Parity Between Library & Docker Container**: Ensure that all enhancements available in the Docker version can be configured and used equivalently in the library.

### **2. Enhanced Observability & Metrics**
- **Expanded Logging & Export Options**: Integrate with logging frameworks like Logstash or Prometheus.
- **Real-Time Monitoring CLI**: View active routes, success rates, and proxy health from the terminal.
- **API-Based Metrics Retrieval**: Fetch detailed proxy analytics via API.

### **3. Extensibility & Customization**
- **Plugin System for Custom Logic**: Allow external modules to extend routing capabilities.
- **Rate Limiting & Request Shaping**: Fine-grained request throttling to mimic human-like browsing behavior.


