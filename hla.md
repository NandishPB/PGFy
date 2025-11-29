### **System Architecture Diagram**
```
┌─────────────────────────────────────────────────────────────────────┐
│                          Frontend Layer                             │
│  (React/Vue.js - SPA with responsive design for mobile & desktop)   │
└──────────┬────────────────────────────────────────────────┬─────────┘
           │                                                 │
           │ HTTP/HTTPS (REST API / GraphQL)                │
           │                                                 │
┌──────────▼─────────────────────────────────────────────────▼────────┐
│                        API Gateway Layer                            │
│  - Authentication & Authorization                                  │
                                     
│  - Request/Response Validation                                     │
│  - CORS Handling                                                   │
└──────────┬────────────────────────────────────────────────┬─────────┘
           │                                                 │
┌──────────▼──────────────┐                    ┌────────────▼──────────┐
│   Microservices Layer   │                    │  Admin Services       │
├───────────────────────────────────────────────────────────────────────┤
│ 1. Auth Service          │                    │ - Hotel Management    │
│    - Sign-up/Sign-in     │                    │ - User Management     │
│    - JWT Token Gen       │                    │ - Booking Management  │
│    - 2FA/OTP             │                    
│                          │               
│ 2. Hotel Service         │                    └───────────────────────┘
│    - Hotel CRUD          │
│    - Search & Filter     │
│    - Amenities Mgmt      │
│                          │
│ 3. Room Service          │
│    - Room CRUD           │
│    - Inventory Mgmt      │
│    - Dynamic Pricing     │
│                          │
│ 4. Booking Service       │
│    - Booking CRUD        │
│    - Booking Status      │
│    - Availability Check  │
│                          │                       │
│ 6. Review Service        │
│    - Review CRUD         │
│    - Rating Calculation  │
│    - Moderation          │
│                          │
│                          │ │
└──────────┬───────────────┘
           │
┌──────────▼────────────────────────────────────────────────────────┐
│                      Data Layer                                    │
├─────────────────────────────────────────────────────────────────────┤
│ Primary Database            
│ (PostgreSQL/MySQL)            
│ - Users                 
│ - Hotels                
│ - Bookings               
│                                  
│                                                  
│                                               
└──────────┬────────────────────────────────────────────────────────┘
  
---