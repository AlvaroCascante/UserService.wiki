# Functionality Flow

This page describes the core functionality flow for managing applications, roles, and users in the UserService.

## Overview

The UserService provides a hierarchical structure for managing applications, roles, and users.  Each application can have multiple roles, and users can be assigned to applications with specific roles.

## Flow Diagram

```
Application → Roles → Users
```

## 1. Create an Application

Applications are the top-level entities in the UserService that group roles and users together.

### Default Application
- **Name:** `UserService`
- **Description:** By default, there is a "UserService" application created automatically
- **Purpose:** Serves as the primary application container for the service

### Custom Applications
You can create additional applications as needed for different services or modules in your system. 

## Default Roles Assignment

When a new application is created, default roles are automatically assigned to ensure proper initial configuration.  

### Key Details:
- **Default Roles Source**: Default roles are stored in the `DefaultData` table
- **Assignment Trigger**:  Automatic assignment occurs during app creation
- **Maintenance**: These default roles are maintained by the `SYSTEM` user
- **Purpose**: Ensures that newly created applications have the necessary baseline roles configured immediately

### Process Flow:
1. New application creation initiated
2. System queries `DefaultData` table for default roles
3. Default roles are automatically assigned to the new application
4. Assignment is recorded with `SYSTEM` user as the maintainer
---

## 2. Add Roles to the Application

Roles define the permissions and access levels within an application.

### Default Role
- **Application:** `UserService`
- **Role Name:** `SYSTEM`
- **Description:** The UserService app has a SYSTEM role created by default
- **Purpose:** Administrative and system-level operations

### Adding Custom Roles

**Important:** Add as many roles to the app as you want. These roles should match your application configuration.

**Requirements:**
- Role names should be unique within the application
- Roles must be associated with an existing application
- Role names should align with your application's security configuration

**Example Roles:**
- `ADMIN` - Administrative users
- `USER` - Regular users
- `MANAGER` - Management-level access
- `VIEWER` - Read-only access

---

## 3. Add Users to the Application

Users are assigned to applications with specific roles that determine their permissions.

### Default User
- **Username:** `SYSTEM`
- **Application:** `UserService`
- **Role:** `SYSTEM`
- **Description:** A SYSTEM user with the SYSTEM role for the UserService app is created by default
- **Purpose:** Internal system operations and bootstrapping

### Adding Custom Users

You can add as many users as you want to an application.

**Requirements:**
- A user must be assigned to an existing application
- A role existing for the app must be specified when adding a user
- Users can have different roles in different applications

**User Assignment Flow:**
1. Ensure the application exists
2. Ensure the desired role exists for that application
3. Create the user and assign them to the application with the specified role

---

## Complete Flow Example

```
1. Create Application: "PaymentService"
   └── Default: "UserService" (already exists)

2. Add Roles to Application:
   ├── UserService → SYSTEM (default)
   ├── PaymentService → ADMIN
   ├── PaymentService → USER
   └── PaymentService → VIEWER

3. Add Users to Application:
   ├── SYSTEM user → UserService → SYSTEM role (default)
   ├── john.doe → PaymentService → ADMIN role
   ├── jane.smith → PaymentService → USER role
   └── bob.viewer → PaymentService → VIEWER role
```

---

## Validation Rules

✅ **Application must exist** before adding roles  
✅ **Role must exist** for the application before assigning users  
✅ **Role names should match** application configuration  
✅ **One role per user** per application (or multiple if supported)

---

## Next Steps

- [API Documentation](API-Documentation) - Learn how to interact with these entities via API
- [Configuration Guide](Configuration-Guide) - Configure roles in your application settings
- [Security Setup](Security-Setup) - Configure authentication and authorization

---

## Related Documentation

- [Home](Home)
- [Deployment Guide](Deployment-Guide)
- [Troubleshooting](Troubleshooting)