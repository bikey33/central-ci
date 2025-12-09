# Central GitOps Repository

This is the central GitOps repository for managing multiple projects across the organization using Kubernetes.

## Repository Structure

```
central-ci/
├── app/                          # Application deployment manifests
│   └── <project-name>/          # Project-specific applications
│       ├── backend/
│       ├── frontend/
│       └── database/
│
├── cluster/                      # Environment-specific cluster configurations
│   ├── dev/                     # Development environment
│   │   └── <project-name>/
│   ├── staging/                 # Staging environment
│   │   └── <project-name>/
│   └── prod/                    # Production environment
│       └── <project-name>/
│
└── infra/                        # Infrastructure resources
    ├── dev/                     # Development infrastructure
    │   └── <project-name>/
    │       ├── namespace.yaml
    │       ├── resource-quota.yaml
    │       ├── service-account.yaml
    │       └── network-policy.yaml
    ├── staging/                 # Staging infrastructure
    │   └── <project-name>/
    └── prod/                    # Production infrastructure
        └── <project-name>/
```

## Current Projects

### globomantics-hotel

A hotel booking application with the following components:
- **Backend**: Node.js backend service
- **Frontend**: Angular frontend service
- **Database**: MongoDB database

#### Application Structure

- **app/globomantics-hotel/**: Base application deployment manifests
  - `backend/deployment.yaml`: Backend service deployment
  - `frontend/deployment.yaml`: Frontend service deployment
  - `database/deployment.yaml`: Database deployment

#### Environment Configurations

Each environment (dev, staging, prod) has:
- **Cluster configs** (`cluster/<env>/globomantics-hotel/`): Environment-specific application configurations
  - Replica counts
  - Resource limits
  - Environment-specific patches

- **Infrastructure** (`infra/<env>/globomantics-hotel/`): Infrastructure resources
  - **Namespace**: Isolated namespace for the project
  - **Resource Quota**: Resource limits per environment
  - **Service Account**: Service account for the application
  - **Network Policy**: Network security policies

#### Environment Differences

- **Dev**: Minimal resources, 1 replica per service
- **Staging**: Medium resources, 2 replicas per service
- **Prod**: High resources, 3 replicas per service

## GitOps Workflow

1. **Infrastructure First**: Apply infrastructure resources (namespace, quotas, policies)
2. **Application Deployment**: Deploy applications using Kustomize overlays
3. **Environment Promotion**: Promote changes through dev → staging → prod

## Usage

### Apply Infrastructure

```bash
# Development
kubectl apply -k infra/dev/globomantics-hotel/

# Staging
kubectl apply -k infra/staging/globomantics-hotel/

# Production
kubectl apply -k infra/prod/globomantics-hotel/
```

### Deploy Applications

```bash
# Development
kubectl apply -k cluster/dev/globomantics-hotel/

# Staging
kubectl apply -k cluster/staging/globomantics-hotel/

# Production
kubectl apply -k cluster/prod/globomantics-hotel/
```

## Adding New Projects

To add a new project:

1. Create application manifests in `app/<project-name>/`
2. Create environment configs in `cluster/<env>/<project-name>/`
3. Create infrastructure resources in `infra/<env>/<project-name>/`
4. Update this README with project details
