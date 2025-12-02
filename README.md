# **Smart Travel Booking Platform – ICT21840**

## **ITS 4243 - Microservices and Cloud Computing | Assignment 02**

**Title: Smart Travel Booking Platform – Inter-Service Communication Using REST API, Feign Client, and
WebClient**

Objective:
Build a distributed travel booking backend platform containing 6 microservices.

---

# **Microservices**

| Service                  | Port   | Description                                 |
| ------------------------ | ------ | ------------------------------------------- |
| **user-service**         | `8080` | Manages user profiles                       |
| **flight-service**       | `8081` | Manages flights & seat reservations         |
| **hotel-service**        | `8082` | Manages hotels & room reservations          |
| **booking-service**      | `8083` | Main orchestrator for end-to-end booking    |
| **payment-service**      | `8084` | Handles payments and payment confirmation   |
| **notification-service** | `8085` | Sends notifications|

---
# **Inter-Service Communication Rules**

| From → To              | Method       | Type |
| ---------------------- | ------------ | ---- |
| Booking → User         | WebClient    | REST |
| Booking → Flight       | Feign Client | REST |
| Booking → Hotel        | Feign Client | REST |
| Booking → Notification | WebClient    | REST |
| Payment → Booking      | WebClient    | REST |

---

# **End-to-End Booking Flow**

### **1. Create Booking**

User sends:

```json
{
  "userId": 1,
  "flightId": 1,
  "hotelId": 1,
  "travelDate": "2025-12-01"
}
```

### **2. Booking-Service executes orchestration**

1. **Validate User** via WebClient → user-service
2. **Check Flight Availability** via Feign → flight-service
3. **Check Hotel Availability** via Feign → hotel-service
4. **Calculate total cost**
5. Save booking with status → **PENDING**
6. Trigger notification with WebClient → notification-service

### **3. Process payment**

User sends:

```json
{
  "bookingId": 1,
  "userId": 1,
  "amount": 749.99
}
```
After payment → booking updated to **CONFIRMED**

---

# **Service Responsibilities**

### **1. user-service**

* Create user
* Update user
* Get user by ID
* Paged listing

### **2. flight-service**

* CRUD flights
* Check availability
* Reserve seats 

### **3. hotel-service**

* CRUD hotels
* Check room availability
* Reserve rooms

### **4. booking-service**

* Validate user
* Validate flight/hotel
* Calculate total price
* Save booking
* Confirm booking
* Update booking status

### **5. payment-service**

* Process payment
* Notify booking-service of success
* Save payment record

### **6. notification-service**

* Send messages

---

# **Folder Structure**

```
smart-travel-platform/
│
├── user-service/
├── flight-service/
├── hotel-service/
├── booking-service/
├── payment-service/
└── notification-service/
```


