# 🤖 DocuMind AI – Intelligent AI-Powered Document Assistant

**DocuMind AI** is an AI-powered document interaction platform that allows users to upload PDF documents and interact with their content through natural language conversations. It uses Retrieval-Augmented Generation (RAG) to generate context-aware answers based on uploaded documents, making information retrieval faster and easier.

Instead of manually searching through lengthy documents, users can simply ask questions and receive relevant, AI-generated answers with document and page-level source citations.

## 🚀 Key Features

- **AI-Powered Chat:** Ask questions about uploaded documents using natural language.
- **PDF Document Upload:** Upload and manage PDF documents through an intuitive interface.
- **Retrieval-Augmented Generation (RAG):** Retrieves relevant document content before generating responses.
- **Semantic Search:** Uses vector embeddings and similarity search to find contextually relevant information.
- **Source Citations:** Displays document names and page references to support generated answers.
- **Intelligent Fallback:** Provides an appropriate response when the requested information is not available in the uploaded documents.
- **Secure Authentication:** JWT-based authentication with BCrypt password hashing.
- **Role-Based Access Control:** Supports USER and ADMIN roles.
- **Admin Dashboard:** Provides administrative functionality and user management.
- **Conversation Interface:** Offers an interactive chat experience for document-based queries.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Tailwind CSS |
| Backend | Java 21, Spring Boot |
| Database | Supabase PostgreSQL |
| Vector Search | pgvector |
| AI Integration | Google Gemini API |
| Authentication | JWT, BCrypt |
| Document Processing | Apache PDFBox |
| Storage | Supabase Storage |
| API Communication | REST APIs |

## 📸 Project Screenshots

### 1. Home Page

The home page introduces DocuMind AI and provides users with an overview of the platform and its AI-powered document interaction capabilities.

![DocuMind AI Home Page](./Scarrenshort%20DA/Home%20page%20DA.png)

### 1. Dashboard

The dashboard provides users with an overview of their document workspace and quick access to the application's main features.

![DocuMind AI Dashboard](./Scarrenshort%20DA/Dashboard%20DA.png)

### 2. Document Upload

Users can upload PDF documents that are processed and prepared for AI-powered document retrieval and interaction.

![Document Upload](./Scarrenshort%20DA/Document%20Upload%20DA.png)

### 3. AI Chat Interface

The interactive chat interface allows users to ask questions about their uploaded documents and receive context-aware AI responses.

![AI Chat Interface](./Scarrenshort%20DA/Chat%20sectio%20DA.png)

### 4. AI Response with Source References

The application generates answers using relevant document content and provides source references to help users verify the information.

![AI Response](./Scarrenshort%20DA/Response%20DA.png)

### 5. Intelligent Fallback Mechanism

When the uploaded documents do not contain sufficient information to answer a question, the system provides an appropriate fallback response rather than generating unsupported information.

![Fallback Response](./Scarrenshort%20DA/Fall%20Back%20DA.png)

## ⚙️ How It Works

1. **User Authentication:** Users securely log in to the application.
2. **Document Upload:** Users upload PDF documents through the frontend.
3. **Document Processing:** Apache PDFBox extracts text from uploaded documents.
4. **Semantic Chunking:** Extracted content is divided into meaningful chunks.
5. **Vector Embeddings:** Document chunks are converted into vector representations.
6. **Vector Storage:** Embeddings and document metadata are stored in Supabase PostgreSQL using pgvector.
7. **Question Processing:** Users submit questions through the AI chat interface.
8. **Context Retrieval:** The backend retrieves relevant document chunks using semantic similarity search.
9. **AI Response Generation:** Google Gemini generates answers using the retrieved document context.
10. **Source Citation:** Relevant document and page references are included with the generated response.
11. **Fallback Handling:** If sufficient relevant context is unavailable, the system returns an appropriate fallback response.

## 🏗️ System Architecture

```text
              USER
                |
                v
       React Frontend
                |
          REST API Calls
                |
                v
       Spring Boot Backend
                |
        +-------+--------+
        |                |
        v                v
  Authentication    PDF Processing
   JWT + BCrypt      Apache PDFBox
        |                |
        |                v
        |          Semantic Chunking
        |                |
        |                v
        |          Gemini Embeddings
        |                |
        |                v
        |         Supabase PostgreSQL
        |             + pgvector
        |                |
        +-------+--------+
                |
          User Question
                |
                v
        Semantic Retrieval
                |
                v
         Gemini API (LLM)
                |
                v
       Contextual AI Response
                |
                v
        Source Citations
                |
                v
           USER
```

## 🔐 Security Features

- Secure password hashing using BCrypt.
- JWT-based authentication.
- Role-based authorization for USER and ADMIN.
- Protected backend REST API endpoints.
- Controlled access to application resources.

## 💡 Key Highlights

- Developed a complete full-stack AI-powered application.
- Integrated Java Spring Boot with a modern React frontend.
- Implemented a Retrieval-Augmented Generation architecture.
- Integrated Google Gemini API for intelligent question answering.
- Implemented semantic search using PostgreSQL and pgvector.
- Added document-level and page-level source citations.
- Designed an intelligent fallback mechanism to reduce unsupported AI responses.
- Implemented secure authentication and role-based access control.

## 🎯 Project Objective

The primary objective of DocuMind AI is to simplify document understanding and information retrieval by combining modern full-stack development with generative AI and semantic search technologies.

It transforms static PDF documents into interactive knowledge sources, allowing users to retrieve relevant information through simple natural language conversations.

---

**Built with Java, Spring Boot, React, Supabase, pgvector and Google Gemini AI.**
