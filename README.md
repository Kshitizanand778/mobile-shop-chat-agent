# Mobile Shop Chat Agent

Welcome to the Mobile Shop Chat Agent project! This project aims to create an intelligent shopping chat agent for mobile phones, providing users with a seamless experience in finding and purchasing mobile devices through a chat interface.

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Setup Instructions](#setup-instructions)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)
- [Known Limitations](#known-limitations)

## Project Overview

The Mobile Shop Chat Agent consists of a backend service that handles user queries and a frontend interface for both web and mobile platforms. The backend utilizes natural language processing (NLP) to understand user intents and provide relevant responses.

## Features

- Interactive chat interface for web and mobile users.
- Natural language processing for understanding user queries.
- Integration with a mock database to retrieve mobile phone information.
- Docker support for easy deployment.

## Tech Stack

- **Backend**: Python, Flask, NLP libraries
- **Frontend**: React (Web), React Native (Mobile)
- **Machine Learning**: Python, Jupyter Notebooks
- **Containerization**: Docker
- **Deployment**: Docker Compose, Kubernetes

## Setup Instructions

1. **Clone the repository**:
   ```
   git clone https://github.com/yourusername/mobile-shop-chat-agent.git
   cd mobile-shop-chat-agent
   ```

2. **Backend Setup**:
   - Navigate to the `backend` directory.
   - Install dependencies:
     ```
     pip install -r requirements.txt
     ```
   - Run the backend server:
     ```
     python app/main.py
     ```

3. **Frontend Setup**:
   - For the web application:
     - Navigate to `frontend/web`.
     - Install dependencies:
       ```
       npm install
       ```
     - Start the web application:
       ```
       npm start
       ```

   - For the mobile application:
     - Navigate to `frontend/mobile`.
     - Install dependencies:
       ```
       npm install
       ```
     - Start the mobile application:
       ```
       npm start
       ```

4. **Access the Chat Agent**:
   - Open your web browser and go to `http://localhost:3000` for the web application.
   - Use your mobile device or emulator to access the mobile application.

## Usage

Once the applications are running, users can interact with the chat agent to inquire about mobile phones, receive recommendations, and get assistance with their purchases.

## Contributing

Contributions are welcome! Please read the [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines on how to contribute to this project.

## License

This project is licensed under the MIT License. See the [LICENSE](./LICENSE) file for details.

## Known Limitations

- The chat agent currently relies on a mock database; integration with a real database is planned for future updates.
- NLP capabilities are basic and may not handle complex queries effectively.

Thank you for your interest in the Mobile Shop Chat Agent! We hope you find it useful and enjoyable to work with.
