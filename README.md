# Azure Container Apps - CPU Load Testing

A comprehensive testing suite for evaluating Azure Container Apps scaling behavior under various CPU load conditions. This repository contains multiple containerized applications designed to simulate and test CPU-intensive workloads, helping validate autoscaling capabilities, performance characteristics, and cost efficiency of Azure Container Apps.

## Overview

Testing CPU load with Azure Container Apps scale options involves simulating varying levels of CPU usage to evaluate how containerized applications respond to scaling triggers. Azure Container Apps supports automatic scaling based on CPU thresholds, allowing developers to test how quickly and efficiently instances scale out or in under load. This helps validate performance, cost-efficiency, and resilience of applications in real-world scenarios.

## Technology Stack

- **.NET 9.0** - Primary framework for all applications
- **ASP.NET Core** - Web application framework
- **Docker** - Containerization platform
- **Azure Container Apps** - Hosting and scaling platform
- **Azure Static Web Apps** - Static content hosting
- **Entity Framework Core** - Data access (in PlainWeb app)
- **ASP.NET Core Identity** - Authentication and authorization (in PlainWeb app)
- **SQLite** - Database for PlainWeb app
- **HealthChecks** - Application health monitoring

## Project Architecture

The repository contains three distinct containerized applications, each designed for specific CPU load testing scenarios:

### 1. **TestsAca.CpuLoad** (Console Application)
A standalone console application that generates continuous CPU load by spawning multiple threads (one per processor core) that perform intensive mathematical calculations. This application is designed to maintain sustained high CPU usage.

### 2. **TestsAca.CpuWebAppLoad** (Web API)
A RESTful API service that provides on-demand CPU load generation through HTTP endpoints. Features include:
- **Timed CPU Load**: Generate CPU load for a specified duration
- **Continuous CPU Load**: Generate CPU load indefinitely
- **Health Checks**: Monitor application health
- **Configurable Thread Count**: Automatically scales based on processor count

### 3. **TestsAca.PlainWeb** (Web Application)
A Razor Pages web application with authentication and database integration, used as a baseline application for testing scaling behavior under normal web traffic conditions.

## Prerequisites

Before you begin, ensure you have the following:

- **Azure Account** with permissions to create and manage Azure Container Apps
- **Azure CLI** installed and configured ([Download](https://learn.microsoft.com/en-us/cli/azure/))
- **.NET 9.0 SDK** installed ([Download](https://dotnet.microsoft.com/en-us/download/dotnet/9.0))
- **Docker Desktop** (for local container testing)
- **Basic knowledge** of Kubernetes and container orchestration
- **Azure Container Apps environment** set up
- **Azure Monitor** or similar monitoring tool for tracking CPU usage and scaling events

## Getting Started

### Local Development

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd tests-aca-cpu-load
   ```

2. **Build the solution**:
   ```bash
   cd src/TestsAcaSLN
   dotnet restore
   dotnet build
   ```

3. **Run individual applications**:
   ```bash
   # Console CPU Load Application
   cd TestsAca.CpuLoad
   dotnet run

   # Web API CPU Load Application
   cd TestsAca.CpuWebAppLoad
   dotnet run

   # Plain Web Application
   cd TestsAca.PlainWeb
   dotnet run
   ```

### Docker Deployment

Each application includes a Dockerfile for containerization:

```bash
# Build Docker image (example for CpuWebAppLoad)
cd src/TestsAcaSLN/TestsAca.CpuWebAppLoad
docker build -t tests-aca-cpuwebappload .
docker run -p 8080:80 tests-aca-cpuwebappload
```

### Azure Container Apps Deployment

1. **Create a resource group**:
   ```bash
   az group create --name rg-aca-cpu-test --location eastus
   ```

2. **Create Azure Container Apps environment**:
   ```bash
   az containerapp env create \
     --name aca-env-cpu-test \
     --resource-group rg-aca-cpu-test \
     --location eastus
   ```

3. **Build and push Docker image to Azure Container Registry**:
   ```bash
   # Create Azure Container Registry (if not exists)
   az acr create \
     --name <your-acr-name> \
     --resource-group rg-aca-cpu-test \
     --sku Basic
   
   # Build and push image
   az acr build \
     --registry <your-acr-name> \
     --image tests-aca-cpuwebappload:latest \
     --file ./Dockerfile .
   ```

4. **Deploy the application**:
   ```bash
   az containerapp create \
     --name aca-cpuwebappload \
     --resource-group rg-aca-cpu-test \
     --environment aca-env-cpu-test \
     --image <your-acr-name>.azurecr.io/tests-aca-cpuwebappload:latest \
     --registry-server <your-acr-name>.azurecr.io \
     --target-port 80 \
     --ingress external \
     --min-replicas 1 \
     --max-replicas 10
   ```

5. **Configure CPU-based scaling**:
   ```bash
   az containerapp update \
     --name aca-cpuwebappload \
     --resource-group rg-aca-cpu-test \
     --scale-rule-name cpu-scaling \
     --scale-rule-type cpu \
     --scale-rule-metadata type=Utilization value=70
   ```

## Project Structure

```
tests-aca-cpu-load/
├── .github/
│   ├── agents/              # GitHub Copilot agent configurations
│   └── workflows/           # CI/CD workflows (Azure Static Web Apps)
├── src/
│   ├── StaticPages/         # Static HTML content
│   │   └── error.html       # Error page
│   └── TestsAcaSLN/         # Main solution
│       ├── TestsAca.CpuLoad/              # Console CPU load generator
│       │   ├── Program.cs
│       │   ├── Dockerfile
│       │   └── TestsAca.CpuLoad.csproj
│       ├── TestsAca.CpuWebAppLoad/        # Web API CPU load generator
│       │   ├── Controllers/
│       │   │   └── CpuLoadController.cs   # API endpoints
│       │   ├── Program.cs
│       │   ├── Dockerfile
│       │   └── TestsAca.CpuWebAppLoad.csproj
│       ├── TestsAca.PlainWeb/             # Web application with Identity
│       │   ├── Pages/                     # Razor Pages
│       │   ├── wwwroot/                   # Static files
│       │   ├── Program.cs
│       │   ├── Dockerfile
│       │   └── TestsAca.PlainWeb.csproj
│       └── TestsAcaSLN.sln                # Solution file
├── .gitignore
└── README.md
```

## Key Features

### CPU Load API Endpoints

The **TestsAca.CpuWebAppLoad** application exposes the following endpoints:

#### 1. Timed CPU Load Generation
```http
GET /loads/cpu-with-time-limit?seconds=30
```
Generates intensive CPU load for a specified duration (default: 30 seconds). The application spawns multiple threads (2x processor count) that perform continuous mathematical calculations.

**Response**:
```json
"CPU load generation started for 30 seconds."
```

#### 2. Continuous CPU Load Generation
```http
GET /loads/cpu-no-time-limit
```
Generates continuous CPU load without any time limit. Useful for sustained load testing and scaling threshold evaluation.

**Response**:
```
200 OK
```
*Note: This endpoint does not return a response body as it maintains an infinite loop.*

#### 3. Health Check
```http
GET /isalive
```
Returns application health status with detailed health check information.

### Console CPU Load Generator

The **TestsAca.CpuLoad** application automatically:
- Detects available CPU cores
- Spawns one background thread per core
- Performs continuous mathematical calculations (square root operations)
- Maintains high CPU utilization indefinitely

### Web Application Features

The **TestsAca.PlainWeb** application includes:
- ASP.NET Core Identity authentication
- SQLite database integration
- Razor Pages UI
- Health check endpoints
- Static file serving

## Testing Scenarios

### 1. Set Up Azure Container Apps Environment

- Create a resource group in Azure
- Set up an Azure Container Apps environment
- Deploy your containerized application to the Azure Container Apps environment
- Configure the application to expose metrics for CPU usage
- Configure scaling rules based on CPU usage (e.g., scale out when CPU usage exceeds 70% and scale in when it drops below 30%)
- Set minimum and maximum instance counts for scaling
- Set up logging and monitoring to track CPU usage and scaling events
- Configure Azure Monitor alerts to notify of scaling events and CPU usage thresholds
- Document the initial configuration and scaling rules for reference
- Ensure the application is stateless or can handle state appropriately during scaling events
- Review Azure Container Apps pricing to understand cost implications

### 2. Simulate CPU Load

- Use the provided API endpoints or console application to generate CPU load
- Use external load testing tools (Apache JMeter, Locust) to generate HTTP traffic
- Gradually increase the load to observe how the application scales
- Monitor CPU usage and scaling events in real-time using Azure Monitor
- Record the time taken for scaling events to occur after reaching CPU thresholds
- Test various load patterns: steady load, spike load, gradual increase
- Validate that scaling triggers work as configured
- Measure response times during scaling events

### 3. Monitor and Analyze

- Use Azure Monitor to track CPU metrics and scaling events
- Analyze logs for application behavior during high load
- Review scaling event timing and effectiveness
- Document performance characteristics and cost implications

## Development Workflow

### CI/CD Pipeline

The repository includes a GitHub Actions workflow for Azure Static Web Apps deployment:

- **Trigger**: Pushes to `main` branch or pull requests
- **Build**: Automated build and deployment
- **Deploy**: Deploys static content to Azure Static Web Apps
- **Location**: `.github/workflows/azure-static-web-apps-polite-dune-032d84d03.yml`

### Branching Strategy

- `main` - Production-ready code
- Feature branches for new functionality
- Pull requests required for merging to main

## Coding Standards

- **.NET 9.0** with nullable reference types enabled
- **Implicit usings** enabled for cleaner code
- **Docker** support with Linux containers
- **Health checks** implemented for all web applications
- **Logging** using ASP.NET Core's built-in logging infrastructure
- **Configuration** through appsettings.json and environment variables

## Testing

### Health Checks

All web applications include health check endpoints:
- **CpuWebAppLoad**: `/isalive` (with detailed UI response)
- **PlainWeb**: `/health`

### Manual Testing

1. **API Testing**: Use the included `Local.http` file for testing API endpoints
2. **Load Testing**: Deploy to Azure Container Apps and monitor scaling behavior
3. **Local Testing**: Run applications locally with Docker or dotnet CLI

### Monitoring

- Enable Application Insights for detailed telemetry
- Configure Azure Monitor for CPU metrics and scaling events
- Review application logs for errors and performance issues

## Contributing

Contributions are welcome! To contribute to this project:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes following the coding standards
4. Test your changes locally
5. Commit your changes (`git commit -m 'Add amazing feature'`)
6. Push to the branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

Please ensure your code:
- Follows existing coding conventions
- Includes appropriate error handling
- Works with Docker containerization
- Is compatible with Azure Container Apps deployment

## Additional Resources

- [Azure Container Apps Documentation](https://learn.microsoft.com/en-us/azure/container-apps/)
- [Azure Monitor Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/)
- [.NET 9.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/9.0)
- [Azure CLI Documentation](https://learn.microsoft.com/en-us/cli/azure/)
- [Apache JMeter](https://jmeter.apache.org/) - Load testing tool
- [Locust](https://locust.io/) - Python-based load testing tool

## License

This project is provided as-is for testing and educational purposes. Please review your organization's policies before using in production environments.

---

**Note**: This repository is designed for testing Azure Container Apps scaling behavior. Be mindful of Azure costs when running sustained high-CPU workloads.
