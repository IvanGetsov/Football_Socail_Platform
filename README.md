#  Football Social Platform

A modern social media platform dedicated to football enthusiasts, built with a microservices architecture to provide scalable and robust functionality for sharing posts, connecting with other fans, and engaging with football content.

##  Features

### Core Functionality
- **User Management**: Complete user registration, authentication, and profile management
- **Social Posts**: Create, share, and interact with football-related content
- **Real-time Updates**: Stay connected with live updates and notifications
- **Scalable Architecture**: Microservices-based design for optimal performance

### User Features
-  **User Profiles**: Personalized profiles with football preferences
-  **Post Creation**: Share thoughts, match analysis, and football content
-  **Social Interaction**: Like, comment, and engage with community posts
-  **Content Discovery**: Explore posts from fellow football fans
-  **Secure Authentication**: Safe and secure user authentication system

### Technical Features
-  **Microservices Architecture**: Modular and scalable service design
-  **API Gateway**: Centralized routing and request management
-  **Service Discovery**: Automatic service registration and discovery
-  **Responsive Frontend**: Modern web interface for all devices
-  **High Performance**: Optimized for speed and reliability

## Tech Stack

### Backend Services
- **Java/Spring Boot** - Microservices framework
- **Spring Cloud Gateway** - API Gateway service
- **Eureka Server** - Service discovery and registration
- **Spring Data JPA** - Data persistence layer
- **MySQL/PostgreSQL** - Primary database (specify your choice)
- **Docker** - Containerization

### Frontend
- **React.js** - Modern JavaScript framework
- **HTML5/CSS3** - Web technologies
- **JavaScript/TypeScript** - Programming languages
- **Responsive Design** - Mobile-first approach

### Infrastructure
- **Docker Compose** - Multi-container orchestration
- **RESTful APIs** - Service communication
- **Microservices Pattern** - Distributed architecture

## Development Setup

### Prerequisites
- **Java 11+** - Required for Spring Boot services
- **Node.js 16+** - Required for frontend development
- **Docker & Docker Compose** - For containerization
- **MySQL/PostgreSQL** - Database server
- **Git** - Version control

### Installation Steps

1. **Clone the Repository**
   \`\`\`bash
   git clone https://github.com/IvanGetsov/Football_Socail_Platform.git
   cd Football_Socail_Platform
   \`\`\`

2. **Setup Backend Services**
   
   **Start Discovery Service (Eureka Server):**
   \`\`\`bash
   cd discovery-service
   ./mvnw spring-boot:run
   \`\`\`
   
   **Start API Gateway:**
   \`\`\`bash
   cd api-gateway\ service
   ./mvnw spring-boot:run
   \`\`\`
   
   **Start User Service:**
   \`\`\`bash
   cd user-service
   ./mvnw spring-boot:run
   \`\`\`
   
   **Start Post Service:**
   \`\`\`bash
   cd post-service
   ./mvnw spring-boot:run
   \`\`\`

3. **Setup Frontend**
   \`\`\`bash
   cd frontend
   npm install
   npm start
   \`\`\`

4. **Database Setup**
   - Create a MySQL/PostgreSQL database
   - Update database configuration in each service's `application.properties`
   - Run database migrations if available
