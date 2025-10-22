# DSTI DevOps Lab 02

A simple Node.js web server using Express framework, created as part of the DSTI DevOps course.

## Description

This project demonstrates the fundamentals of creating a Node.js web application following DevOps best practices. It implements a basic HTTP server that displays a "Hello world!" message on the home page.

## Features

- ✅ Express web server
- ✅ Simple routing (GET /)
- ✅ Port configuration (3000)
- ✅ Error handling
- ✅ NPM scripts for easy management

## Prerequisites

Before running this project, make sure you have installed:

- [Node.js](https://nodejs.org/) (v14 or higher)
- [npm](https://www.npmjs.com/) (comes with Node.js)
- [Git](https://git-scm.com/)

## Installation

1. Clone the repository:

```bash
git clone git@github.com:YOUR_USERNAME/dsti-devops-lab02.git
cd dsti-devops-lab02
```

2. Install dependencies:

```bash
npm install
```

## Usage

### Start the server

```bash
npm start
```

The server will start on `http://localhost:3000`

### Test the application

Open your browser and navigate to:
```
http://localhost:3000
```

You should see the message: **"Hello world!"**

### Stop the server

Press `Ctrl + C` in the terminal

## Project Structure

```
dsti-devops-lab02/
├── index.js           # Main application file
├── package.json       # Project configuration and dependencies
├── package-lock.json  # Locked versions of dependencies
├── CHANGELOG.md       # Project history and changes
├── README.md          # Project documentation (this file)
└── node_modules/      # Dependencies (auto-generated)
```

## NPM Scripts

- `npm start` - Start the web server
- `npm test` - Run tests (not yet implemented)

## Technology Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Package Manager**: npm

## Development

To modify the application:

1. Edit `index.js` to change the server behavior
2. Update `CHANGELOG.md` to document your changes
3. Test your changes by running `npm start`
4. Commit your changes with a descriptive message

## Version

Current version: **1.0.0**

See [CHANGELOG.md](CHANGELOG.md) for version history.

## Author

**DSTI Student**
- Course: DevOps
- Module: 02 - DevOps Introduction
- Year: 2025

## License

ISC

## Resources

- [Express Documentation](https://expressjs.com/)
- [Node.js Documentation](https://nodejs.org/docs/)
- [npm Documentation](https://docs.npmjs.com/)
- [DevOps Best Practices](https://www.atlassian.com/devops)

---

*Created as part of DSTI DevOps course - Module 02*
