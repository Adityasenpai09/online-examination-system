# Frontend Installation & Run Guide

This document explains how to install dependencies and run the frontend application.

---

## Prerequisites

- Node.js (recommended LTS version)
- npm

---

## Installation

Navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

### Handling Legacy Peer Dependency Warnings

If you encounter legacy peer dependency warnings or errors during installation, run:

```bash
npm install --legacy-peer-deps
```

---

## Running the Application

### Development Mode

Starts the development server with hot reloading:

```bash
npm run dev
```

### Standard Start

```bash
npm start
```

---

## Build (Optional)

If your project supports production builds:

```bash
npm run build
```

---

## Notes

- Ensure environment variables (if any) are correctly configured before running.
- Refer to project-specific configuration files for customization.
