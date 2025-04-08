# 📘 TGA Tax Tracker Wiki

Welcome to the finance_tracker wiki!

## 🔧 Version Control: Git

This project uses **Git** as the version control system, and it's hosted on **GitHub**.

### Why Git?
1. **Collaboration Friendly**  
   Git enables multiple developers to work on the same project simultaneously with branching, merging, and pull request workflows.

2. **Powerful Versioning**  
   Tracks every change in the codebase with history and rollback capabilities, helping with debugging and release management.

3. **Community & Tooling**  
   Git is industry-standard and supported by a massive ecosystem including IDEs, CI/CD tools, and platforms like GitHub, GitLab, Bitbucket.

## 📂 Repository Overview

The main repository includes:

- **Frontend**: Built using Flutter
- **Backend**: Firebase Auth & Cloud Firestore
- **State Management**: Provider
- **Security**: Firebase Rules + No card data stored
- **Features**: 
  - Secure Login/Signup
  - Dashboard Overview
  - Transaction Tracking
  - Card Payments
  - Profile Management
  - Password Change

## 🔐 Security Strategy
- Firebase Authentication for user login
- Firestore Rules to restrict unauthorized access
- Encrypted data handling with no sensitive data (like card numbers) stored locally

## 🗓️ Current Sprint Focus
- [x] Setup secure password change screen
- [x] Improve dashboard UI responsiveness
- [x] Add icons for all transaction categories
