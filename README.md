# Python AI Search with Azure OpenAI and Azure AI Search on Azure App Service

This project demonstrates retrieval augmented generation (RAG) using FastAPI, Azure OpenAI, and Azure AI Search, deployed to Azure App Service, and secured with passwordless authentication through managed identities. For a comprehensive tutorial that shows how to use this sample, see [Tutorial: Build a Retrieval Augmented Generation with Azure OpenAI and Azure AI Search (FastAPI)](https://learn.microsoft.com/azure/app-service/tutorial-ai-openai-search-python).

## Features

- **FastAPI** web application with a chat interface using Thymeleaf templates.
- **RAG implementation** using Azure App Service, Azure OpenAI, and Azure AI Search.
- **Hybrid search** combining vector search, keyword matching, and semantic ranking.
- **Citation display** showing the sources of information in responses.
- **Enterprise-ready security** with managed identities and RBAC role assignments.
- **Zero trust configuration** supporting Azure OpenAI on Your Data best practices.

## Hybrid Search Implementation

This application leverages Azure AI Search's hybrid search capabilities to provide more relevant and accurate results:

- **Vector search**: Uses embedding models to convert text into vector representations, enabling similarity search based on meaning rather than keywords.
   
- **Keyword matching**: Traditional keyword-based search to capture exact matches and specific terms.
   
- **Semantic ranking**: Advanced AI-powered re-ranking that improves search relevance by understanding the semantic meaning of queries and documents.

The combination of these approaches ensures the most relevant information is retrieved before being passed to the Azure OpenAI service for generating responses, providing more accurate, contextually aware answers with proper citations.

## Azure Resources

The application requires the following Azure resources:

- **Azure App Service**: Hosts the Spring Boot web application.
- **Azure OpenAI**: Provides GPT model for chat completions and embedding model for vectorization.
- **Azure AI Search**: Provides vector search and semantic ranking capabilities.
- **Azure Storage Account**: Stores documents and document chunks.

## Get started

### Prerequisites

- [Azure CLI](https://docs.microsoft.com/cli/azure/install-azure-cli)
- [Bicep CLI](https://learn.microsoft.com/azure/azure-resource-manager/bicep/install)
- Python 3.8+
- Azure subscription with permissions to create resources

### 1. Deploy Azure Infrastructure

This codebase uses Bicep templates to provision the required Azure resources.

1. **Log in to Azure**
   ```bash
   az login
   ```

2. **Set your subscription (if needed)**
   ```bash
   az account set --subscription "<your-subscription-id>"
   ```

3. **Create a resource group**
   ```bash
   az group create --name <resource-group-name> --location <location>
   ```

4. **Set up environment variables**
   The Bicep deployment uses environment variables referenced in `infra/main.parameters.json`. Set these before deployment:
   
   ```bash
   export RG="rag-sample"
   export AZURE_ENV_NAME="rag-sample"
   export SEARCH_INDEX_NAME="rag-sample-index"
   export USER_PRINCIPAL_ID=$(az ad signed-in-user show --query id -o tsv)

   az deployment group create \
     --resource-group $RG \
     --template-file infra/main.bicep \
     --parameters environmentName="$AZURE_ENV_NAME" \
                  searchIndexName="$SEARCH_INDEX_NAME" \
                  userPrincipalId="$USER_PRINCIPAL_ID"
   ```

5. **Deploy the Bicep template**
   ```bash
   az deployment group create \
     --resource-group $RG \
     --template-file infra/main.bicep \
     --parameters @infra/main.parameters.json
   ```

### 2. Set Up Local Development

1. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

2. **Configure environment variables**
   Set the required environment variables for Azure services. Check the application configuration files for the specific variables needed (typically in `app/config`).

3. **Upload sample documents**
   Use the sample documents in the `sample-docs/` directory to populate your Azure AI Search index. Follow the Azure portal instructions or use the Azure CLI to upload and index the documents.

4. **Run the application locally**
   ```bash
   python main.py
   ```

5. **Access the application**
   Open `http://127.0.0.1:8000` in your browser.

### 3. Sample Documents

The `sample-docs/` directory contains sample documents for testing:
- Product catalog and company information
- Support services and contact information  
- FAQ about products and services
- Privacy policy and data handling practices
- Warranty terms and conditions

Upload these documents to your Azure AI Search service to test the RAG functionality.

For a comprehensive tutorial, see [Tutorial: Build a Retrieval Augmented Generation with Azure OpenAI and Azure AI Search (FastAPI)](https://learn.microsoft.com/azure/app-service/tutorial-ai-openai-search-python).

## Role Assignments

The following RBAC role assignments are **automatically configured** during the Bicep deployment to enable secure service-to-service communication:

| Role Assignment | Assignee | Target Resource | Purpose |
|-----------------|----------|----------------|---------|
| Cognitive Services OpenAI User | App Service | Azure OpenAI | Allows the web application to call the Azure OpenAI service for chat completions. |
| Search Index Data Reader | Azure OpenAI | Azure AI Search | Enables the OpenAI service to query data from the search index during inference. |
| Search Service Contributor | Azure OpenAI | Azure AI Search | Allows the OpenAI service to query the index schema for auto fields mapping. |
| Storage Blob Data Contributor | Azure OpenAI | Storage Account | Allows OpenAI to read from the input container and write preprocessed results. |
| Cognitive Services OpenAI Contributor | Azure AI Search | Azure OpenAI | Enables the Azure AI Search service to access Azure OpenAI's embedding endpoint. |
| Storage Blob Data Reader | Azure AI Search | Storage Account | Allows Azure AI Search to read document blobs and chunk blobs. |

**Note**: All these role assignments are included in the `infra/main.bicep` template and are deployed automatically. No manual role assignment steps are required.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
