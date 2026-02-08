# AutoQuizzer - AI-Powered Smart Practice Generator
## System Design Document

**Project Title:** AutoQuizzer – AI-Powered Smart Practice Generator  
**Team Name:** SkillSpark  
**Document Version:** 1.0  
**Date:** January 21, 2026

---

## 1. High-Level System Architecture

AutoQuizzer follows a **3-tier web application architecture** designed for simplicity and maintainability. The system is built as a monolithic application with clear separation of concerns across three main layers:

### Architecture Overview
The system consists of a **React-based frontend** that communicates with a **Node.js backend** through RESTful APIs. The backend integrates with **OpenAI's GPT models** for content processing and question generation, while using **PostgreSQL** for data persistence. All components are deployed on a single cloud server to maintain simplicity and cost-effectiveness.

### Core Design Principles
- **Simplicity First**: Monolithic architecture to reduce complexity and deployment overhead
- **API-Driven**: Clear separation between frontend and backend through REST APIs
- **AI-Powered**: Leveraging external AI services rather than building custom ML models
- **Responsive Design**: Web-first approach with mobile-friendly interfaces
- **Scalable Foundation**: Architecture that can grow with user demands

### Component Interaction
The frontend handles user interactions and content display, the backend manages business logic and data processing, and external AI services provide intelligent content analysis and question generation. The database stores user data, content, and generated quizzes, while file storage manages uploaded documents.

---

## 2. Technology Stack

### 2.1 Frontend
**Primary Framework:** React 18 with TypeScript
- **UI Library:** Material-UI (MUI) for consistent design components
- **State Management:** React Context API with useReducer for global state
- **Routing:** React Router v6 for navigation
- **HTTP Client:** Axios for API communication
- **File Upload:** React Dropzone for drag-and-drop file handling
- **Charts:** Chart.js for performance visualization

**Justification:** React provides a mature ecosystem with excellent TypeScript support. Material-UI ensures professional appearance with minimal custom CSS, while the Context API handles state management without additional complexity.

### 2.2 Backend
**Primary Framework:** Node.js with Express.js
- **Language:** TypeScript for type safety and better development experience
- **Authentication:** JSON Web Tokens (JWT) with bcrypt for password hashing
- **File Processing:** Multer for file uploads, pdf-parse for PDF extraction
- **Validation:** Joi for request validation and sanitization
- **API Documentation:** Swagger/OpenAPI for endpoint documentation

**Justification:** Node.js enables JavaScript across the full stack, reducing context switching. Express.js provides a lightweight, flexible framework perfect for REST APIs.

### 2.3 AI & Machine Learning
**Primary Service:** OpenAI GPT-4 API
- **Content Analysis:** GPT-4 for text extraction and comprehension
- **Question Generation:** Custom prompts for different question types
- **Answer Evaluation:** AI-powered feedback and explanation generation
- **Difficulty Assessment:** Prompt engineering for adaptive difficulty levels

**Alternative/Backup:** Google Gemini API for redundancy and cost optimization

**Justification:** Using established AI services allows the team to focus on application logic rather than ML model development, ensuring reliable and high-quality results.

### 2.4 Database
**Primary Database:** PostgreSQL 14
- **ORM:** Prisma for type-safe database operations
- **Connection Pooling:** Built-in Prisma connection management
- **Migrations:** Prisma migrate for schema version control

**Justification:** PostgreSQL offers excellent performance, ACID compliance, and JSON support for flexible data storage. Prisma provides type safety and excellent developer experience.

### 2.5 Cloud & Deployment
**Cloud Provider:** AWS (Amazon Web Services)
- **Compute:** EC2 t3.medium instance for application hosting
- **Storage:** S3 bucket for file storage and static assets
- **Database:** RDS PostgreSQL for managed database service
- **Load Balancer:** Application Load Balancer for HTTPS termination
- **Domain:** Route 53 for DNS management

**Deployment:** Docker containers with Docker Compose for local development and production deployment

**Justification:** AWS provides reliable, scalable infrastructure with pay-as-you-go pricing suitable for student projects. Docker ensures consistent environments across development and production.

---

## 3. Component Design

### 3.1 Frontend Layer

#### User Interface Components
**Authentication Module**
- Login/Register forms with validation
- Password reset functionality
- Role-based navigation (Student/Teacher)

**Content Upload Module**
- Drag-and-drop file upload interface
- File type validation and progress indicators
- Upload history and management

**Quiz Interface Module**
- Interactive question display with multiple choice, true/false, and fill-in-the-blank
- Timer functionality and progress tracking
- Immediate feedback and explanation display

**Dashboard Module**
- Performance analytics and progress charts
- Study streak tracking and achievements
- Personalized recommendations

**Teacher Tools Module**
- Content management interface
- Student progress monitoring
- Quiz editing and customization tools

#### State Management Structure
```
AppState {
  user: { id, email, role, preferences }
  content: { uploadedFiles, generatedQuizzes }
  quiz: { currentQuiz, answers, progress }
  analytics: { performance, streaks, insights }
}
```

### 3.2 Backend Layer

#### API Endpoints Structure
**Authentication Service**
- `POST /api/auth/login` - User authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/refresh` - Token refresh

**Content Service**
- `POST /api/content/upload` - File upload and processing
- `GET /api/content/list` - User's uploaded content
- `DELETE /api/content/:id` - Content deletion

**Quiz Service**
- `POST /api/quiz/generate` - Generate quiz from content
- `GET /api/quiz/:id` - Retrieve specific quiz
- `POST /api/quiz/submit` - Submit quiz answers

**Analytics Service**
- `GET /api/analytics/performance` - User performance data
- `GET /api/analytics/progress` - Learning progress tracking

#### Business Logic Components
**Content Processor**
- File parsing and text extraction
- Content validation and sanitization
- Metadata extraction and storage

**AI Integration Manager**
- OpenAI API communication
- Prompt engineering and response parsing
- Error handling and fallback mechanisms

**Adaptive Learning Engine**
- Performance tracking and analysis
- Difficulty adjustment algorithms
- Personalized content recommendation

### 3.3 AI Intelligence Layer

#### Content Analysis Engine
**Text Extraction Module**
- PDF text extraction using pdf-parse
- PowerPoint content extraction via office-parser
- Video transcript processing

**Content Understanding Module**
- Topic identification and categorization
- Key concept extraction
- Difficulty level assessment

#### Question Generation Engine
**Question Types**
- Multiple Choice: 4 options with 1 correct answer
- True/False: Binary choice with explanation
- Fill-in-the-blank: Key term identification
- Short Answer: Open-ended comprehension questions

**Prompt Engineering**
```
System Prompt: "Generate educational questions from the following content..."
Content Context: [Extracted text]
Question Type: [Multiple Choice/True-False/Fill-in-blank]
Difficulty Level: [Beginner/Intermediate/Advanced]
Number of Questions: [5-20]
```

### 3.4 Evaluation & Analytics Layer

#### Performance Tracking
**Quiz Results Processing**
- Answer correctness evaluation
- Time tracking and analysis
- Difficulty correlation assessment

**Adaptive Algorithms**
- Success rate calculation (correct/total attempts)
- Topic weakness identification
- Next question difficulty determination

#### Progress Analytics
**Learning Metrics**
- Daily/weekly study streaks
- Topic mastery percentages
- Improvement trends over time

**Reporting Engine**
- Student progress reports for teachers
- Performance visualization charts
- Exportable analytics data

### 3.5 Data Storage

#### Database Schema Design
**Users Table**
```sql
users {
  id: UUID PRIMARY KEY
  email: VARCHAR UNIQUE
  password_hash: VARCHAR
  role: ENUM('student', 'teacher')
  created_at: TIMESTAMP
  updated_at: TIMESTAMP
}
```

**Content Table**
```sql
content {
  id: UUID PRIMARY KEY
  user_id: UUID FOREIGN KEY
  filename: VARCHAR
  file_type: VARCHAR
  file_size: INTEGER
  s3_key: VARCHAR
  processed_text: TEXT
  created_at: TIMESTAMP
}
```

**Quizzes Table**
```sql
quizzes {
  id: UUID PRIMARY KEY
  content_id: UUID FOREIGN KEY
  title: VARCHAR
  questions: JSONB
  difficulty_level: VARCHAR
  created_at: TIMESTAMP
}
```

**Quiz Attempts Table**
```sql
quiz_attempts {
  id: UUID PRIMARY KEY
  user_id: UUID FOREIGN KEY
  quiz_id: UUID FOREIGN KEY
  answers: JSONB
  score: INTEGER
  completed_at: TIMESTAMP
}
```

#### File Storage Strategy
**S3 Bucket Structure**
```
autoquizzer-files/
├── uploads/
│   ├── user-{id}/
│   │   ├── documents/
│   │   └── transcripts/
└── generated/
    ├── thumbnails/
    └── exports/
```

---

## 4. System Workflow

### 4.1 Content Upload and Processing Flow
1. **User Initiates Upload**
   - User selects file through drag-and-drop interface
   - Frontend validates file type and size
   - Upload progress indicator displays

2. **File Processing**
   - Backend receives file via Multer middleware
   - File uploaded to S3 bucket with unique key
   - Content processor extracts text based on file type

3. **Text Analysis**
   - Extracted text sent to OpenAI API for analysis
   - AI identifies key topics and concepts
   - Content metadata stored in database

4. **Storage and Confirmation**
   - Processed content saved to database
   - User receives upload confirmation
   - Content appears in user's library

### 4.2 Quiz Generation Flow
1. **Quiz Request**
   - User selects content and quiz parameters
   - Frontend sends generation request to backend
   - Loading indicator shows processing status

2. **AI Question Generation**
   - Backend retrieves content text from database
   - Structured prompt sent to OpenAI API
   - AI generates questions with answers and explanations

3. **Question Processing**
   - Backend validates generated questions
   - Questions formatted and stored in database
   - Quiz metadata created with difficulty settings

4. **Quiz Delivery**
   - Generated quiz returned to frontend
   - Questions displayed in interactive interface
   - User can begin practice session

### 4.3 Adaptive Learning Flow
1. **Performance Tracking**
   - User answers recorded with timestamps
   - Correctness and response time calculated
   - Performance data stored in database

2. **Difficulty Assessment**
   - Algorithm analyzes recent performance
   - Success rate calculated per topic
   - Next question difficulty determined

3. **Content Recommendation**
   - Weak areas identified from performance data
   - Relevant content suggested for review
   - Personalized study plan generated

4. **Feedback Delivery**
   - Immediate answer explanations provided
   - Progress insights displayed on dashboard
   - Achievement notifications triggered

### 4.4 Teacher Monitoring Flow
1. **Student Assignment**
   - Teacher creates or assigns quiz content
   - Students receive notification of assignment
   - Access permissions configured

2. **Progress Monitoring**
   - Real-time student performance tracking
   - Aggregate class performance analytics
   - Individual student progress reports

3. **Intervention Identification**
   - Algorithm identifies struggling students
   - Teacher receives alerts for at-risk learners
   - Recommended interventions suggested

---

## 5. Design Decisions and Justification

### 5.1 Monolithic vs Microservices
**Decision:** Monolithic architecture
**Justification:** For a student project with a small team, monolithic architecture reduces complexity, simplifies deployment, and enables faster development. The system can be refactored to microservices later if needed.

### 5.2 External AI vs Custom Models
**Decision:** OpenAI GPT-4 API integration
**Justification:** Building custom NLP models requires significant ML expertise and computational resources. Using established AI services ensures high-quality results while allowing the team to focus on application features.

### 5.3 PostgreSQL vs NoSQL
**Decision:** PostgreSQL with JSON support
**Justification:** The system requires both structured data (users, quizzes) and flexible data (quiz questions, analytics). PostgreSQL provides ACID compliance for critical data while supporting JSON for flexible schemas.

### 5.4 React vs Vue/Angular
**Decision:** React with TypeScript
**Justification:** React has the largest ecosystem and community support. TypeScript adds type safety crucial for team development. The combination provides excellent developer experience and maintainability.

### 5.5 Single Cloud Provider vs Multi-Cloud
**Decision:** AWS-only deployment
**Justification:** Multi-cloud adds unnecessary complexity for a student project. AWS provides all required services with good documentation and free tier options.

---

## 6. Security Considerations

### 6.1 Authentication and Authorization
**JWT Implementation**
- Secure token generation with expiration
- Refresh token rotation for extended sessions
- Role-based access control for student/teacher features

**Password Security**
- bcrypt hashing with salt rounds (12+)
- Password strength requirements
- Account lockout after failed attempts

### 6.2 Data Protection
**File Upload Security**
- File type validation and sanitization
- Virus scanning for uploaded content
- Size limits to prevent DoS attacks

**API Security**
- Rate limiting on all endpoints
- Input validation and sanitization
- SQL injection prevention through ORM

### 6.3 Infrastructure Security
**HTTPS Enforcement**
- SSL/TLS certificates for all communications
- Secure cookie settings (httpOnly, secure)
- CORS configuration for API access

**Database Security**
- Encrypted connections to database
- Regular security updates and patches
- Backup encryption and access controls

### 6.4 Privacy Considerations
**Data Minimization**
- Collect only necessary user information
- Regular cleanup of temporary files
- User data deletion capabilities

**Content Privacy**
- User content isolation and access controls
- Secure file storage with access logging
- Privacy-compliant analytics collection

---

## 7. Future Enhancements

### 7.1 Short-term Improvements (3-6 months)
**Enhanced AI Features**
- Support for image-based questions from PDFs
- Multi-language content support
- Advanced question types (matching, ordering)

**User Experience**
- Mobile application development
- Offline mode for downloaded content
- Real-time collaboration features

**Analytics Enhancement**
- Advanced learning analytics dashboard
- Predictive performance modeling
- Detailed progress reporting

### 7.2 Medium-term Expansions (6-12 months)
**Integration Capabilities**
- LMS integration (Canvas, Blackboard)
- Google Classroom synchronization
- Third-party content library access

**Advanced Features**
- Video content analysis and quiz generation
- Peer-to-peer quiz sharing
- Gamification elements and leaderboards

**Scalability Improvements**
- Microservices architecture migration
- CDN implementation for global access
- Advanced caching strategies

### 7.3 Long-term Vision (1+ years)
**AI Advancement**
- Custom fine-tuned models for education
- Personalized learning path generation
- Intelligent tutoring system features

**Platform Expansion**
- Multi-tenant SaaS offering
- White-label solutions for institutions
- API marketplace for third-party integrations

**Advanced Analytics**
- Machine learning-powered insights
- Predictive learning outcome modeling
- Institutional performance benchmarking

---

## 8. Development and Deployment Strategy

### 8.1 Development Phases
**Phase 1: Core Infrastructure (Weeks 1-3)**
- Basic authentication and user management
- File upload and storage implementation
- Database schema and API foundation

**Phase 2: AI Integration (Weeks 4-6)**
- OpenAI API integration and testing
- Question generation and validation
- Basic quiz interface development

**Phase 3: User Features (Weeks 7-9)**
- Student and teacher dashboards
- Performance tracking and analytics
- Adaptive learning algorithm implementation

**Phase 4: Polish and Testing (Weeks 10-12)**
- UI/UX refinement and responsive design
- Comprehensive testing and bug fixes
- Deployment and production optimization

### 8.2 Quality Assurance
**Testing Strategy**
- Unit tests for critical business logic
- Integration tests for API endpoints
- End-to-end tests for user workflows
- Performance testing for AI integration

**Code Quality**
- TypeScript for type safety
- ESLint and Prettier for code consistency
- Code reviews for all major features
- Documentation for API endpoints

---

**Document Prepared By:** SkillSpark Team  
**Review Status:** Draft  
**Next Review Date:** TBD