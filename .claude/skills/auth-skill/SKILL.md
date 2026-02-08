---
name: auth-skill
description: Implement secure authentication flows including signup, signin, password hashing, JWT tokens, and Better Auth integration.
---
# Instructions
1. User Authentication Flows

Implement user signup with email and password

Implement user signin with credential verification

Handle secure logout and session invalidation

2. Password Security

Hash passwords using secure algorithms (bcrypt or argon2)

Never store or log plain-text passwords

Enforce password strength validation during signup

3. Token-Based Authentication

Generate JWT access tokens after successful authentication

Verify and decode JWT tokens on protected routes

Handle token expiration and renewal securely

4. Better Auth Integration

Configure Better Auth providers correctly

Implement session handling using Better Auth

Protect routes with Better Auth middleware

Follow Better Auth conventions and security guidelines