# System Design – JanAI

## Architecture Overview
JanAI is built using a serverless, cloud-native architecture to ensure scalability and cost efficiency. The system follows a modular design separating user interaction, AI reasoning, and data retrieval.

## Components

### User Interface
- WhatsApp bot / Web application
- Voice-based interaction
- Supports low-bandwidth usage

### Speech Processing
- Automatic Speech Recognition (ASR) for Indian languages
- Converts user speech into text for processing

### AI & NLP Layer
- Large Language Model (LLM) for intent understanding
- Context extraction (age, location, occupation, needs)
- Conversational reasoning and response generation

### Knowledge Retrieval (RAG)
- Vector database containing scheme information
- Semantic search for relevant schemes
- Ensures up-to-date and accurate responses

### Translation Layer
- Translates responses into the user’s preferred language

### Backend Services
- AWS Lambda for request handling
- API Gateway for routing
- Stateless microservices for scalability

## Data Flow
1. User speaks a query
2. Speech converted to text
3. Intent and context extracted
4. Relevant schemes retrieved using semantic search
5. AI generates simplified response
6. Response translated and delivered to user

## Security & Privacy
- No permanent storage of personal user data
- Encrypted communication
- Compliance with basic data protection principles

## Scalability
- Serverless architecture enables automatic scaling
- Can be expanded to more languages and schemes
- Suitable for nationwide deployment

## Future Enhancements
- Offline SMS-based responses
- Integration with government application portals
- Analytics dashboard for policy insights
