# amplifyapp
Amplify Console CI/CD Demo

## Overview

This repository serves as a demonstration of AWS Amplify Console's CI/CD capabilities. AWS Amplify Console provides a complete workflow for developing, deploying, and hosting modern web applications with built-in CI/CD.

## Features

- **Continuous Deployment**: Automatic builds and deployments on code commits
- **Branch-based Environments**: Deploy multiple environments from different Git branches
- **Preview Deployments**: Test features before merging with per-PR deployments
- **Built-in CDN**: Global content delivery with Amazon CloudFront
- **Custom Domains**: Easy setup with free SSL/TLS certificates
- **Backend Integration**: Seamless integration with AWS Amplify backend resources

## Getting Started

### Prerequisites

- AWS Account
- Git repository (GitHub, GitLab, Bitbucket, or AWS CodeCommit)
- Node.js and npm (for local development)

### Quick Setup

1. **Connect Your Repository**
   - Navigate to [AWS Amplify Console](https://console.aws.amazon.com/amplify/)
   - Click "New app" → "Host web app"
   - Connect your Git provider and select this repository

2. **Configure Build Settings**
   - Amplify will auto-detect your framework
   - Customize `amplify.yml` if needed (see configuration files section)
   - Set environment variables in the Amplify Console

3. **Deploy**
   - Amplify will automatically build and deploy your application
   - Access your app via the provided amplifyapp.com domain
   - Optionally configure a custom domain

### Configuration Files

This repository includes template configuration files following AWS best practices:

- **`amplify.yml`**: Amplify Console build specification
  - Defines build phases (preBuild, build, postBuild)
  - Configures output artifacts
  - Sets custom headers for security and performance
  - Manages caching strategies

- **`buildspec.yml`**: AWS CodeBuild specification (alternative to Amplify builds)
  - For custom CI/CD pipelines with AWS CodePipeline
  - Defines detailed build phases and commands
  - Configures artifacts and caching
  - Supports test reporting and code coverage

## Documentation

### AWS Best Practices

📚 **[AWS_BEST_PRACTICES.md](./AWS_BEST_PRACTICES.md)** - Comprehensive guide covering:

1. **AWS Amplify Deployment Best Practices**
   - Branch strategies and environment management
   - Build optimization and caching
   - Custom domain configuration
   - Monorepo support

2. **Security Best Practices**
   - IAM roles and permissions
   - Authentication with Amazon Cognito
   - Authorization and access control
   - Data protection and encryption
   - Code security

3. **Performance Optimization Guidelines**
   - Frontend optimization (code splitting, lazy loading)
   - Backend optimization (API caching, Lambda tuning)
   - Global performance with CloudFront
   - Monitoring and metrics

4. **Cost Optimization Recommendations**
   - Amplify Console cost reduction
   - Backend service optimization
   - Monitoring and alerting for costs
   - Development environment management

5. **Monitoring and Logging with CloudWatch**
   - Application and access logs
   - Custom metrics and alarms
   - CloudWatch dashboards
   - AWS X-Ray tracing
   - Real User Monitoring (RUM)

6. **CI/CD Pipeline Best Practices**
   - Automated builds and deployments
   - Testing strategies
   - Deployment strategies (blue/green, feature flags)
   - Rollback procedures
   - Multi-environment management

7. **Infrastructure as Code Recommendations**
   - AWS Amplify CLI
   - AWS CloudFormation
   - AWS CDK
   - Terraform alternatives
   - Version control and automation

8. **Backup and Disaster Recovery**
   - Backup strategies for data and applications
   - Disaster recovery planning (RTO/RPO)
   - Multi-region deployment
   - High availability design
   - Recovery testing procedures

## Project Structure

```
amplifyapp/
├── README.md                    # This file
├── AWS_BEST_PRACTICES.md        # Comprehensive AWS best practices guide
├── amplify.yml                  # Amplify Console build specification
├── buildspec.yml                # AWS CodeBuild specification (optional)
├── src/                         # Application source code (to be added)
├── public/                      # Static assets (to be added)
└── amplify/                     # Amplify backend configuration (if using Amplify CLI)
```

## Development Workflow

### Local Development

```bash
# Install dependencies
npm install

# Run development server
npm start

# Build for production
npm run build

# Run tests
npm test
```

### Amplify CLI (Optional)

If using Amplify backend resources:

```bash
# Install Amplify CLI
npm install -g @aws-amplify/cli

# Initialize Amplify in your project
amplify init

# Add backend resources
amplify add auth      # Add authentication
amplify add api       # Add API (REST or GraphQL)
amplify add storage   # Add storage
amplify add function  # Add Lambda functions

# Push changes to AWS
amplify push

# Pull latest backend environment
amplify pull
```

## Branch Strategy

- **`main`**: Production environment
  - Auto-deploys to production URL
  - Protected branch with required reviews
  - Deploys to custom domain (if configured)

- **`develop`**: Staging environment
  - Auto-deploys to staging URL
  - Used for testing before production release
  - Integration testing environment

- **`feature/*`**: Feature branches
  - Enables preview deployments (per-PR)
  - Automatically deleted after merge
  - Isolated testing environment

## Environment Variables

Configure environment variables in Amplify Console (not in code):

- **Frontend Variables**: Prefix with `REACT_APP_`, `NEXT_PUBLIC_`, `VUE_APP_`, etc.
- **Backend Variables**: API endpoints, service URLs
- **Secrets**: Use AWS Secrets Manager or Systems Manager Parameter Store

Example:
```
REACT_APP_API_URL=https://api.example.com
REACT_APP_REGION=us-east-1
```

## Custom Domain Setup

1. Navigate to "Domain management" in Amplify Console
2. Add your custom domain
3. Update DNS records as instructed
4. Amplify automatically provisions SSL/TLS certificate
5. Configure redirects (www to non-www or vice versa)

## Monitoring and Troubleshooting

### Build Logs
- View real-time build logs in Amplify Console
- Check for dependency installation errors
- Verify build command output

### Application Logs
- Enable CloudWatch Logs for backend functions
- Use browser console for frontend debugging
- Implement structured logging

### Common Issues

**Build Failures:**
- Check Node.js version compatibility
- Verify all dependencies in package.json
- Review build command in amplify.yml

**Deploy Failures:**
- Check IAM role permissions
- Verify backend resource provisioning
- Review CloudFormation stack events

## Security Best Practices

✅ **Do:**
- Use environment variables for configuration
- Enable HTTPS custom domains
- Implement authentication (Cognito)
- Enable AWS WAF for APIs
- Use IAM roles with least privilege
- Enable CloudTrail logging
- Implement Content Security Policy headers

❌ **Don't:**
- Commit secrets or API keys to repository
- Use overly permissive IAM policies
- Disable SSL/TLS certificates
- Expose sensitive data in frontend code
- Use long-lived AWS credentials

## Performance Tips

- Enable caching in amplify.yml
- Optimize images and assets
- Use code splitting and lazy loading
- Implement service workers for PWAs
- Enable compression (Gzip/Brotli)
- Minimize bundle size
- Use CloudFront CDN effectively

## Cost Optimization

- Clean up unused feature branch deployments
- Optimize build times (caching dependencies)
- Use appropriate backend service tiers
- Set up billing alerts in AWS Budgets
- Review and delete unused resources
- Use tags for cost allocation

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Resources

### AWS Documentation
- [AWS Amplify Documentation](https://docs.amplify.aws/)
- [Amplify Console User Guide](https://docs.aws.amazon.com/amplify/latest/userguide/)
- [Amplify CLI Documentation](https://docs.amplify.aws/cli/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

### Tools
- [AWS Amplify Console](https://console.aws.amazon.com/amplify/)
- [AWS CloudWatch](https://console.aws.amazon.com/cloudwatch/)
- [AWS Cost Explorer](https://console.aws.amazon.com/cost-management/)

### Community
- [AWS Amplify GitHub](https://github.com/aws-amplify)
- [AWS Amplify Discord](https://discord.gg/amplify)
- [AWS re:Post](https://repost.aws/)

## Support

For issues and questions:
- Check the [AWS_BEST_PRACTICES.md](./AWS_BEST_PRACTICES.md) guide
- Review [AWS Amplify documentation](https://docs.amplify.aws/)
- Ask in [AWS Amplify Discord community](https://discord.gg/amplify)
- Open an issue in this repository

## License

This project is provided as a demonstration and template for AWS Amplify Console CI/CD.

---

**Note**: This is a demo repository. Customize the configuration files and best practices based on your specific application requirements and organizational policies.
