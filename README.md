        name: CI/CD Pipeline
      on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v4
    - name: Use Node.js
      uses: actions/setup-node@v4
      with:
        node-version: '18'
    - name: Install dependencies
      run: npm install
    - name: Run tests
      run: npm test

  deploy:
    needs: build-and-test # This job depends on the successful completion of 'build-and-test'
    runs-on: ubuntu-latest
    environment: production # Define an environment for deployment
    if: github.ref == 'refs/heads/main' # Only deploy on pushes to the main branch

    steps:
    - uses: actions/checkout@v4
    - name: Deploy to production
      run: |
        
        echo "Deploying application to production..."
        # Example: Deploying to a cloud service using a CLI
        # az webapp deploy --name my-app --resource-group my-resource-group --src-path .
