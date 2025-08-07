# Notes App Queue Consumer

A robust RabbitMQ consumer service for the Notes App that processes export requests and sends notes via email. This service acts as a background worker that listens to a message queue and handles asynchronous note export operations.

## 🚀 Features

- **Asynchronous Processing**: Handles note export requests asynchronously via RabbitMQ
- **Email Integration**: Automatically sends exported notes as email attachments
- **Database Integration**: Fetches notes from PostgreSQL database
- **Error Handling**: Comprehensive error handling and logging
- **Scalable Architecture**: Built with microservices pattern in mind

## 📋 Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Architecture](#architecture)
- [API Reference](#api-reference)
- [Environment Variables](#environment-variables)
- [Development](#development)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)

## 🔧 Prerequisites

Before running this project, ensure you have the following installed:

- **Node.js** (v14 or higher)
- **npm** (Node Package Manager)
- **PostgreSQL** (v12 or higher)
- **RabbitMQ** (v3.8 or higher)

## 📦 Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd notes-app-queue-consumer
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the root directory (see [Configuration](#configuration))

## ⚙️ Configuration

Create a `.env` file in the root directory with the following variables:

```env
# RabbitMQ Configuration
RABBITMQ_SERVER=amqp://localhost
QUEUE_NAME=export:notes

# Database Configuration
PGUSER=your_database_user
PGHOST=localhost
PGPASSWORD=your_database_password
PGDATABASE=notesapp
PGPORT=5432

# SMTP Configuration
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=your-email-password
```

## 🚀 Usage

### Development Mode
```bash
npm run dev
```

### Production Mode
```bash
npm start
```

The consumer will start listening to the specified queue and process any incoming export requests.

## 🏗️ Architecture

### Project Structure
```
notes-app-queue-consumer/
├── src/
│   ├── consumer.js      # Main consumer entry point
│   ├── listener.js      # Message processing logic
│   ├── NotesService.js  # Database operations
│   ├── MailSender.js    # Email sending functionality
├── package.json
├── .env.example
└── README.md
```

### Data Flow
1. **Message Queue**: Listens to RabbitMQ queue for export requests
2. **Processing**: Extracts user ID and target email from message
3. **Database**: Fetches user's notes from PostgreSQL
4. **Email**: Sends notes as JSON attachment to specified email

### Components

#### Consumer (`src/consumer.js`)
- Establishes connection to RabbitMQ
- Creates and manages message queue
- Starts message consumption

#### Listener (`src/listener.js`)
- Processes incoming messages
- Orchestrates the export workflow
- Handles errors and logging

#### NotesService (`src/NotesService.js`)
- Database abstraction layer
- Fetches notes for a specific user
- Handles both owned and collaborated notes

#### MailSender (`src/MailSender.js`)
- Email configuration and sending
- Creates email with JSON attachment
- Uses nodemailer for SMTP integration

## 📡 API Reference

### Message Format
The consumer expects messages in the following JSON format:

```json
{
  "userId": "string",
  "targetEmail": "string"
}
```

### Response
- **Success**: Notes exported and sent via email
- **Error**: Error logged to console, message acknowledged

## 🔐 Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `RABBITMQ_SERVER` | RabbitMQ connection string | `amqp://localhost` |
| `PGUSER` | PostgreSQL username | - |
| `PGHOST` | PostgreSQL host | `localhost` |
| `PGPASSWORD` | PostgreSQL password | - |
| `SMTP_HOST` | SMTP server host | - |
| `SMTP_USER` | SMTP username | - |
| `SMTP_PASSWORD` | SMTP password | - |

## 🛠️ Development

### Available Scripts
- `npm start` - Start the consumer
- `npm run dev` - Start with nodemon for development
- `npm run lint` - Run ESLint with auto-fix
- `npm run eslint` - Run ESLint

### Code Style
This project uses ESLint with Airbnb configuration. Run linting with:
```bash
npm run lint
```

## 🚀 Deployment

### Docker Deployment
```dockerfile
FROM node:16-alpine

WORKDIR /app
COPY package*.json ./
RUN npm install --production

COPY . .

CMD ["npm", "start"]
```

### Environment Setup
1. Set up RabbitMQ server
2. Configure PostgreSQL database
3. Set up SMTP credentials
4. Deploy consumer service

## 🔍 Troubleshooting

### Common Issues

#### Connection Refused
```
Error: connect ECONNREFUSED 127.0.0.1:5672
```
**Solution**: Ensure RabbitMQ is running on the specified host and port.

#### Database Connection Error
```
Error: connect ECONNREFUSED 127.0.0.1:5432
```
**Solution**: Verify PostgreSQL is running and credentials are correct.

#### SMTP Authentication Error
```
Error: Invalid login
```
**Solution**: Check SMTP credentials and ensure less secure apps are enabled if using Gmail.

### Debug Mode
Enable debug logging by setting:
```env
NODE_ENV=development
```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## 🙋 Support

For support, email support@notesapp.com or join our Slack channel.
