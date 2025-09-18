# DevOps Submission - Microservices E-Commerce Project

This project demonstrates a microservices architecture implementation for an E-Commerce system using Node.js, Docker, Kubernetes, and RabbitMQ message queuing. The project consists of two main services: Order Service and Shipping Service, orchestrated using Kubernetes with Istio service mesh.

> **Note**: The `cicd-captures/` folder contains screenshots from a previous DevOps submission project using the [simple-java-maven-app](https://github.com/AbdulGimbul/simple-java-maven-app.git) repository. These CI/CD pipeline screenshots are not related to the current microservices implementation.

## 🏗️ Architecture Overview

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Order Service │───▶│   RabbitMQ      │───▶│ Shipping Service│
│   (Port 3000)   │    │   (Message Queue)│    │   (Port 3001)   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                                              │
         ▼                                              ▼
┌─────────────────┐                            ┌─────────────────┐
│  Istio Gateway  │                            │  Kubernetes     │
│  (Port 80)      │                            │  Services       │
└─────────────────┘                            └─────────────────┘
```

## 📁 Project Structure

```
devops-submission/
├── order-service/                    # Order management microservice
│   ├── index.js                     # Main application file
│   ├── package.json                 # Node.js dependencies
│   ├── Dockerfile                   # Container configuration
│   ├── build_push_image_order_service.sh  # Build & push script
│   └── README.md                    # Service documentation
├── shipping-service/                # Shipping management microservice
│   ├── index.js                     # Main application file
│   ├── package.json                 # Node.js dependencies
│   ├── Dockerfile                   # Container configuration
│   ├── build_push_image_shipping_service.sh  # Build & push script
│   └── README.md                    # Service documentation
├── Kubernetes/                      # Kubernetes manifests
│   ├── kube_manifests_order_services/
│   │   ├── order-gateway.yaml       # Istio Gateway configuration
│   │   └── order-service.yaml       # Order service deployment
│   └── kube_manifests_shipping_service/
│       └── shipping-service.yaml    # Shipping service deployment
├── cicd-captures/                   # CI/CD screenshots (from simple-java-maven-app project)
│   ├── Dashboard Jenkins.png        # Jenkins dashboard screenshot
│   ├── Bagian Prometheus Jenkins.png # Prometheus monitoring screenshot
│   ├── Detail Eksekusi Pipeline.png # Pipeline execution details
│   ├── docker ps.png                # Docker containers status
│   ├── Grafanan Dashboard.png       # Grafana monitoring dashboard
│   └── Metric Explorer.png          # Metrics exploration view
└── README.md                        # This file
```

## 🚀 Services Description

### Order Service
- **Port**: 3000
- **Purpose**: Handles order creation and processing
- **Features**:
  - REST API endpoint: `POST /order`
  - Publishes orders to RabbitMQ queue
  - Environment-based configuration
  - Graceful shutdown handling

### Shipping Service
- **Port**: 3001
- **Purpose**: Processes orders from the queue and handles shipping
- **Features**:
  - Consumes orders from RabbitMQ queue
  - Automatic acknowledgment of processed messages
  - Environment-based configuration

## 🛠️ Technologies Used

- **Backend**: Node.js with Express.js
- **Message Queue**: RabbitMQ (AMQP)
- **Containerization**: Docker
- **Orchestration**: Kubernetes
- **Service Mesh**: Istio
- **Container Registry**: GitHub Container Registry (ghcr.io)

## 📋 Prerequisites

Before running this project, ensure you have the following installed:

- [Docker](https://docs.docker.com/get-docker/) (v20.10+)
- [Kubernetes](https://kubernetes.io/docs/setup/) (v1.21+)
- [Istio](https://istio.io/latest/docs/setup/getting-started/) (v1.12+)
- [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/)
- [Node.js](https://nodejs.org/) (v18+) - for local development
- [npm](https://www.npmjs.com/) (v8+)

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone <repository-url>
cd devops-submission
```

### 2. Set Up Environment Variables

Create `.env` files in both service directories:

**order-service/.env**:
```env
PORT=3000
AMQP_URL=amqp://localhost:5672
```

**shipping-service/.env**:
```env
PORT=3001
AMQP_URL=amqp://localhost:5672
```

### 3. Local Development

#### Start RabbitMQ (using Docker)
```bash
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management
```

#### Run Order Service
```bash
cd order-service
npm install
npm run dev
```

#### Run Shipping Service
```bash
cd shipping-service
npm install
npm run dev
```

### 4. Docker Deployment

#### Build and Push Images
```bash
# Order Service
cd order-service
chmod +x build_push_image_order_service.sh
./build_push_image_order_service.sh

# Shipping Service
cd shipping-service
chmod +x build_push_image_shipping_service.sh
./build_push_image_shipping_service.sh
```

### 5. Kubernetes Deployment

#### Install Istio (if not already installed)
```bash
# Download and install Istio
curl -L https://istio.io/downloadIstio | sh -
cd istio-*
export PATH=$PWD/bin:$PATH

# Install Istio
istioctl install --set values.defaultRevision=default
```

#### Deploy RabbitMQ
```bash
# Install RabbitMQ using Helm
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install my-rabbitmq bitnami/rabbitmq
```

#### Deploy Services
```bash
# Deploy Order Service (includes ConfigMap)
kubectl apply -f Kubernetes/kube_manifests_order_services/

# Deploy Shipping Service
kubectl apply -f Kubernetes/kube_manifests_shipping_service/
```

#### Verify Deployment
```bash
# Check pods
kubectl get pods

# Check services
kubectl get services

# Check ConfigMaps
kubectl get configmaps

# Check Istio gateway
kubectl get gateway
kubectl get virtualservice
```

## 🔧 Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | Service port | 3000 (order), 3001 (shipping) |
| `AMQP_URL` | RabbitMQ connection URL | `amqp://my-rabbitmq:5672` |

### Configuration Management

The project uses **ConfigMaps** for managing environment variables in Kubernetes:

- **Order Service ConfigMap**: `order-service-config`
  - Contains: `AMQP_URL`, `PORT`
  - Automatically injected into pods via `envFrom`
- **Shipping Service**: Still uses direct environment variables (can be migrated to ConfigMap)

### Kubernetes Configuration

- **Order Service**: Exposed on NodePort 30081
- **Shipping Service**: Exposed on NodePort 30080
- **Istio Gateway**: Exposed on port 80
- **RabbitMQ**: Internal cluster service
- **ConfigMaps**: Used for centralized configuration management

## 📡 API Endpoints

### Order Service
- **POST** `/order` - Create a new order
  - **Request Body**:
    ```json
    {
      "order": {
        "id": "order-123",
        "customerId": "customer-456",
        "items": ["item1", "item2"],
        "total": 99.99
      }
    }
    ```

### Shipping Service
- **Internal**: Consumes messages from RabbitMQ queue
- **No direct HTTP endpoints** (message-driven service)

## 🧪 Testing

### Test Order Creation
```bash
# Using curl
curl -X POST http://localhost:3000/order \
  -H "Content-Type: application/json" \
  -d '{
    "order": {
      "id": "test-order-001",
      "customerId": "customer-001",
      "items": ["laptop", "mouse"],
      "total": 1299.99
    }
  }'

# Using Kubernetes (if deployed)
curl -X POST http://<node-ip>:30081/order \
  -H "Content-Type: application/json" \
  -d '{
    "order": {
      "id": "test-order-001",
      "customerId": "customer-001",
      "items": ["laptop", "mouse"],
      "total": 1299.99
    }
  }'
```

## 📊 Monitoring and Logs

### View Logs
```bash
# Order Service logs
kubectl logs -l app=order-service

# Shipping Service logs
kubectl logs -l app=shipping-service

# RabbitMQ logs
kubectl logs -l app.kubernetes.io/name=rabbitmq
```

### Check Service Health
```bash
# Check pod status
kubectl get pods -o wide

# Check service endpoints
kubectl get endpoints

# Check Istio configuration
istioctl proxy-status
```

## 🔍 Troubleshooting

### Common Issues

1. **RabbitMQ Connection Failed**
   - Ensure RabbitMQ is running and accessible
   - Check AMQP_URL environment variable
   - Verify network connectivity

2. **Kubernetes Pods Not Starting**
   - Check resource limits and requests
   - Verify image pull secrets
   - Check pod logs for errors

3. **Istio Gateway Not Working**
   - Ensure Istio is properly installed
   - Check gateway and virtual service configuration
   - Verify Istio sidecar injection

### Debug Commands
```bash
# Check pod events
kubectl describe pod <pod-name>

# Check ConfigMap details
kubectl describe configmap order-service-config

# Check service mesh configuration
istioctl analyze

# Check RabbitMQ status
kubectl exec -it <rabbitmq-pod> -- rabbitmqctl status

# Check environment variables in pod
kubectl exec -it <order-service-pod> -- env | grep -E "(AMQP_URL|PORT)"
```

## 📚 Additional Resources

- [Docker Documentation](https://docs.docker.com/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Istio Documentation](https://istio.io/latest/docs/)
- [RabbitMQ Documentation](https://www.rabbitmq.com/documentation.html)
- [Node.js Documentation](https://nodejs.org/docs/)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the ISC License - see the individual service package.json files for details.

## 👥 Authors

- **Abdul Gimbul** - *Initial work* - [GitHub](https://github.com/AbdulGimbul)

## 🔗 Container Registry Links

- [Order Service Image](https://github.com/AbdulGimbul/a433-microservices/pkgs/container/order-service)
- [Shipping Service Image](https://github.com/AbdulGimbul/a433-microservices/pkgs/container/shipping-service)

---

**Note**: This project is part of a DevOps course submission demonstrating microservices architecture, containerization, and Kubernetes orchestration.
