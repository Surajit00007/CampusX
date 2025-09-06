# CampusXchange Akash Cloud Deployment Guide

This guide will help you deploy the CampusXchange application to Akash Cloud, a decentralized cloud computing platform.

## Prerequisites

### 1. Required Tools
- [Akash CLI](https://docs.akash.network/guides/install)
- [Docker](https://docs.docker.com/get-docker/)
- [Node.js 18+](https://nodejs.org/)
- [Git](https://git-scm.com/)

### 2. Akash Setup
1. Create an Akash account
2. Fund your account with AKT tokens
3. Configure your Akash CLI:
   ```bash
   akash keys add mykey
   akash tx cert generate client --chain-id akashnet-2 --keyring-backend test
   ```

## Deployment Methods

### Method 1: Automated Deployment (Recommended)

1. **Fork this repository** to your GitHub account

2. **Set up GitHub Secrets** in your repository settings:
   - `AKASH_KEY_NAME`: Your Akash key name
   - `AKASH_NODE`: Akash node URL (e.g., `https://rpc.akashnet.net:443`)
   - `AKASH_CHAIN_ID`: Chain ID (e.g., `akashnet-2`)

3. **Update the deployment manifest**:
   - Edit `deploy.yml` and replace `ghcr.io/your-username/campusx-backend:latest` with your actual image URL

4. **Push to main branch** - GitHub Actions will automatically build and deploy

### Method 2: Manual Deployment

1. **Build the Docker image**:
   ```bash
   cd campusx-backend
   docker build -t campusx-backend:latest .
   ```

2. **Push to a container registry**:
   ```bash
   # Tag for your registry
   docker tag campusx-backend:latest your-registry/campusx-backend:latest
   
   # Push to registry
   docker push your-registry/campusx-backend:latest
   ```

3. **Update deploy.yml** with your image URL

4. **Deploy to Akash**:
   ```bash
   akash tx deployment create deploy.yml --from mykey --node https://rpc.akashnet.net:443 --chain-id akashnet-2 --fees 5000uakt --gas auto --gas-adjustment 1.15 -y
   ```

## Configuration

### Environment Variables

The application uses the following environment variables:

| Variable | Description | Default |
|----------|-------------|---------|
| `NODE_ENV` | Environment mode | `production` |
| `PORT` | Server port | `4000` |
| `MONGODB_URI` | MongoDB connection string | `mongodb://mongo:27017/campusxchange` |
| `JWT_SECRET` | JWT signing secret | `your-super-secret-jwt-key` |
| `CORS_ORIGINS` | Allowed CORS origins | `*` |
| `SOCKET_CORS_ORIGINS` | Socket.io CORS origins | `*` |

### Database

The deployment includes a MongoDB instance. Data is persisted using Akash's storage system.

## Monitoring and Management

### Check Deployment Status
```bash
akash query deployment list
```

### Get Service Information
```bash
akash query deployment get <deployment-id>
```

### View Logs
```bash
akash provider logs <provider-address> <deployment-id>
```

### Update Deployment
1. Modify `deploy.yml`
2. Run deployment command again

## Service Endpoints

Once deployed, your application will be available at:
- **Main App**: `http://<your-akash-url>/`
- **Chat Test**: `http://<your-akash-url>/chat-test`
- **API Health**: `http://<your-akash-url>/health`
- **API Base**: `http://<your-akash-url>/v1/`

## Features Included

### Backend Services
- ✅ Express.js REST API
- ✅ Socket.io real-time chat
- ✅ MongoDB database
- ✅ JWT authentication
- ✅ File upload handling
- ✅ CORS configuration
- ✅ Health checks

### Frontend
- ✅ React-like single-page application
- ✅ Real-time chat interface
- ✅ Product listing and management
- ✅ User authentication
- ✅ Responsive design

## Troubleshooting

### Common Issues

1. **Deployment fails with "insufficient funds"**
   - Ensure your Akash account has enough AKT tokens
   - Check current pricing in the deployment manifest

2. **Container fails to start**
   - Check Docker image is accessible
   - Verify environment variables are set correctly
   - Check logs: `akash provider logs <provider> <deployment>`

3. **Database connection issues**
   - Ensure MongoDB service is running
   - Check MONGODB_URI is correct
   - Verify network connectivity between services

4. **CORS errors**
   - Update CORS_ORIGINS environment variable
   - Check frontend is using correct API URL

### Getting Help

- [Akash Documentation](https://docs.akash.network/)
- [Akash Discord](https://discord.gg/akash)
- [GitHub Issues](https://github.com/your-repo/issues)

## Security Considerations

1. **Change default secrets** in production
2. **Use HTTPS** in production (configure reverse proxy)
3. **Limit CORS origins** to your domain
4. **Regular security updates** for dependencies
5. **Monitor logs** for suspicious activity

## Cost Optimization

1. **Right-size resources** based on usage
2. **Use spot pricing** when available
3. **Monitor usage** and adjust accordingly
4. **Clean up unused deployments**

## Scaling

To scale your application:
1. Update the `count` in `deploy.yml`
2. Redeploy with updated configuration
3. Consider load balancing for multiple instances

---

**Note**: This deployment uses Akash's decentralized cloud infrastructure. Your application will run on a distributed network of providers, ensuring high availability and censorship resistance.
