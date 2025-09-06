# CampusXchange - Akash Console Deployment Guide

## 🚀 One-Click Deployment with Akash Console

This repository is optimized for deployment using the [Akash Console](https://console.akash.network/) with automatic CI/CD integration.

## 📋 Pre-Deployment Checklist

### ✅ Repository Setup
- [x] Repository structure optimized for Akash
- [x] `akash.yml` deployment manifest created
- [x] GitHub Actions workflow configured
- [x] Dockerfile optimized for production
- [x] Unnecessary files removed

### ✅ Required Files
- [x] `akash.yml` - Akash deployment configuration
- [x] `campusx-backend/Dockerfile` - Production container
- [x] `campusx-backend/package.json` - Dependencies
- [x] `frontend/campusX.html` - Main application
- [x] `.github/workflows/akash-deploy.yml` - CI/CD pipeline

## 🎯 Deployment Steps

### 1. Fork the Repository
1. Go to [GitHub](https://github.com)
2. Fork this repository to your account
3. Clone your fork locally (optional)

### 2. Deploy via Akash Console
1. **Visit**: [Akash Console Deployment](https://console.akash.network/new-deployment?step=edit-deployment&templateId=akash-network-awesome-akash-automatic-deployment-CICD-template&gitProvider=github)
2. **Connect GitHub**: Authorize Akash to access your repositories
3. **Select Repository**: Choose your forked `campusxchange` repository
4. **Configure Deployment**: 
   - Update the image URL in `akash.yml` if needed
   - Adjust resource requirements if necessary
   - Set environment variables
5. **Deploy**: Click "Deploy" and wait for completion

### 3. Access Your Application
- Your application will be available at the provided Akash URL
- Main app: `https://your-akash-url/`
- API health: `https://your-akash-url/health`

## 🔧 Configuration Options

### Environment Variables
You can customize these in the Akash Console:

```yaml
NODE_ENV: production
PORT: 4000
MONGODB_URI: mongodb://mongo:27017/campusxchange
JWT_SECRET: your-super-secret-jwt-key
CORS_ORIGINS: *
SOCKET_CORS_ORIGINS: *
```

### Resource Requirements
- **Backend**: 1 CPU, 1GB RAM, 10GB storage
- **Database**: 0.5 CPU, 512MB RAM, 5GB storage
- **Total Cost**: ~1500 uakt per month

## 🔄 Automatic Updates

The GitHub Actions workflow will automatically:
1. Build a new Docker image when you push to `main`
2. Push the image to GitHub Container Registry
3. Update the `akash.yml` with the new image reference
4. Trigger a new deployment on Akash

### Manual Updates
1. Make changes to your code
2. Commit and push to `main` branch
3. Wait for GitHub Actions to complete
4. Your deployment will automatically update

## 📊 Monitoring

### Health Checks
- **Basic Health**: `https://your-akash-url/health`
- **API Status**: `https://your-akash-url/api/status`

### Logs
- View logs in the Akash Console
- Monitor resource usage
- Check deployment status

## 🛠️ Troubleshooting

### Common Issues

1. **Deployment Fails**
   - Check the GitHub Actions logs
   - Verify the Docker image builds successfully
   - Ensure all required files are present

2. **Application Won't Start**
   - Check the Akash Console logs
   - Verify environment variables
   - Check database connectivity

3. **Database Connection Issues**
   - Ensure MongoDB service is running
   - Check the MONGODB_URI environment variable
   - Verify network connectivity between services

### Getting Help
- **Akash Console**: Built-in support and documentation
- **GitHub Issues**: Create an issue in this repository
- **Akash Discord**: [Join the community](https://discord.gg/akash)

## 🎉 Features Included

### ✅ Backend Services
- Express.js REST API
- Socket.io real-time chat
- MongoDB database
- JWT authentication
- File upload handling
- CORS configuration
- Health check endpoints

### ✅ Frontend Application
- Single-page application
- Real-time chat interface
- Product listing and management
- User authentication
- Responsive design
- Auto-detection of production URLs

### ✅ Real-time Features
- Live messaging
- Typing indicators
- Negotiation system
- Product-specific chat rooms
- Connection management

## 🔒 Security Features

- JWT token authentication
- CORS protection
- Rate limiting
- Input validation
- File upload security
- Non-root Docker user
- Environment variable protection

## 📈 Performance

- Optimized Docker image
- Efficient resource usage
- Fast startup time
- Scalable architecture
- Health monitoring

## 🎯 Next Steps

1. **Customize**: Update branding and configuration
2. **Domain**: Set up custom domain (optional)
3. **Monitoring**: Set up additional monitoring
4. **Scaling**: Adjust resources as needed
5. **Features**: Add new features and functionality

---

**Your CampusXchange application is ready for deployment on Akash Cloud! 🚀**

The repository is now optimized for the Akash Console with automatic CI/CD integration. Simply fork, connect, and deploy!
