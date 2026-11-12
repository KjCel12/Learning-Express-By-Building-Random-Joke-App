# Random Joke App

A lightweight web server built with Node.js and Express.js that serves programming jokes on demand. 

## Features

* Welcome Endpoint: Greets visitors with instructions on how to use the API.
* Random Joke Generator: Randomly selects and returns a programming joke on each request.
* About Information: Provides details about the server's tech stack.

## Prerequisites

Make sure you have the following installed on your machine:

* Node.js (v18 or higher recommended)
* npm (comes bundled with Node.js)

## Installation & Setup

1. Clone or navigate to the project directory:

```bash
cd build-a-random-joke-app
```

2. Install dependencies:

```bash
npm install
```
3. Start the server:

```bash
npm start
```

The server will start running on http://localhost:3000.

## Usage Examples

```bash
# Get a random joke
curl http://localhost:3000/joke

# View the about message
curl http://localhost:3000/about
```

## Technologies Used

* Node.js — JavaScript runtime environment
* Express.js — Fast, unopinionated web framework for Node.js
