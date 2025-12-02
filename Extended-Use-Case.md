# Truck Sheba System – Extended Use Case Descriptions

## Actor 1: Admin

### Use Case 1: Admin Dashboard Management
**Primary Actor:** Admin  
**Goal:** To manage overall system operations, monitor activities, and maintain data integrity.  
**Precondition:** Admin must be authenticated and logged into the system.  
**Postcondition:** System data and settings are updated successfully.  

**Main Flow:**
1. Admin logs into the dashboard.
2. System displays analytics, pending verifications, and dispute summaries.
3. Admin updates truck or user data if required.
4. Admin monitors and manages service operations.

**Alternative Flow:**
- If access fails, system displays an “Access Denied” message.

---

### Use Case 2: File Disputes
**Primary Actor:** Admin  
**Goal:** To resolve customer or driver disputes.  
**Precondition:** A dispute must be filed by a customer or driver.  
**Postcondition:** The dispute status is updated and resolved.  

**Main Flow:**
1. Admin reviews the dispute report.
2. Admin validates evidence (booking records, payment proofs).
3. Admin decides resolution outcome.
4. System updates dispute status.

**Alternative Flow:**
- If insufficient data, Admin requests more information from involved users.

---

## Actor 2: Customer

### Use Case 3: Search & Book Truck
**Primary Actor:** Customer  
**Goal:** To find and book a suitable truck for transport.  
**Precondition:** Customer must be registered and logged in.  
**Postcondition:** Truck booking request is confirmed.  

**Main Flow:**
1. Customer searches available trucks based on location, load, and category.
2. System displays results.
3. Customer selects truck and proceeds with booking.
4. System confirms and stores booking details.

**Alternative Flow:**
- If no trucks are available, the system suggests alternate timings or routes.

---

### Use Case 4: Make Payment (COD)
**Primary Actor:** Customer  
**Goal:** To complete payment after service via cash on delivery.  
**Precondition:** Booking must be completed.  
**Postcondition:** Payment recorded successfully.  

**Main Flow:**
1. Customer confirms cash payment upon delivery.
2. Driver updates payment status in app.
3. System records payment confirmation.

**Alternative Flow:**
- If payment not confirmed, Admin receives alert for pending payment.

---

### Use Case 5: Rate & Review
**Primary Actor:** Customer  
**Goal:** To provide feedback on the service experience.  
**Precondition:** Service must be completed.  
**Postcondition:** Rating and review stored in system.  

**Main Flow:**
1. Customer navigates to past bookings.
2. Selects completed trip and rates driver/service.
3. Adds optional comments.
4. System updates driver’s profile rating.

**Alternative Flow:**
- If review not submitted, system saves partial feedback.

---

### Use Case 6: Choose Vehicle Category
**Primary Actor:** Customer  
**Goal:** To select a suitable truck category (e.g., mini, heavy, refrigerated).  
**Precondition:** User logged in.  
**Postcondition:** Vehicle type stored for booking search.  

**Main Flow:**
1. Customer views vehicle categories.
2. Selects based on load and distance.
3. System filters search results accordingly.

---

### Use Case 7: Booking & Scheduling
**Primary Actor:** Customer  
**Goal:** To schedule truck booking for a specific time.  
**Precondition:** Customer must have an active account.  
**Postcondition:** Booking scheduled successfully.  

**Main Flow:**
1. Customer selects truck and date/time.
2. System checks availability.
3. Customer confirms booking.
4. System generates booking ID.

---

### Use Case 8: Fare Estimation
**Primary Actor:** Customer  
**Goal:** To estimate cost of transport before booking.  
**Precondition:** Trip details (origin, destination, load) must be provided.  
**Postcondition:** Estimated fare displayed.  

**Main Flow:**
1. Customer enters trip details.
2. System calculates estimated fare based on distance and load.
3. System displays fare summary.

---

### Use Case 9: In-App Chat & Calling
**Primary Actor:** Customer  
**Goal:** To communicate with the driver for coordination.  
**Precondition:** Booking must exist between both parties.  
**Postcondition:** Communication established successfully.  

**Main Flow:**
1. Customer opens in-app chat feature.
2. Initiates call or message.
3. System logs communication history.

---

### Use Case 10: Real-Time Tracking
**Primary Actor:** Customer  
**Goal:** To track the live location of the booked truck.  
**Precondition:** Booking confirmed, driver’s GPS enabled.  
**Postcondition:** Location updates visible to customer.  

**Main Flow:**
1. Customer opens tracking section.
2. System fetches driver’s GPS data.
3. Customer views live route map.

---

## Actor 3: Driver

### Use Case 11: Register & Authenticate
**Primary Actor:** Driver  
**Goal:** To register as a verified service provider.  
**Precondition:** Driver provides valid credentials and documents.  
**Postcondition:** Account verified and activated.  

**Main Flow:**
1. Driver enters personal and vehicle details.
2. Uploads required documents.
3. System verifies and approves account.

---

### Use Case 12: Route Optimization
**Primary Actor:** Driver  
**Goal:** To get the best optimized route for delivery.  
**Precondition:** Active booking and GPS enabled.  
**Postcondition:** Optimized route displayed.  

**Main Flow:**
1. Driver starts trip.
2. System calculates best route using location and traffic data.
3. Driver follows suggested route.

---

### Use Case 13: Insurance & Safety
**Primary Actor:** Driver  
**Goal:** To ensure trip is covered by insurance and safety compliance.  
**Precondition:** Driver must have valid insurance details.  
**Postcondition:** Insurance status verified.  

**Main Flow:**
1. Driver uploads insurance details.
2. System verifies document validity.
3. Insurance details linked with trip record.

---

### Use Case 14: Capacity & Load Verification
**Primary Actor:** Driver  
**Goal:** To verify that truck load matches allowed capacity.  
**Precondition:** Trip assigned to driver.  
**Postcondition:** Load verified and approved.  

**Main Flow:**
1. Driver enters load details.
2. System checks capacity limits.
3. Approval confirmation shown.

---

### Use Case 15: Manage Profile
**Primary Actor:** Driver  
**Goal:** To update profile and truck details.  
**Precondition:** Driver logged in.  
**Postcondition:** Profile information updated successfully.  

**Main Flow:**
1. Driver opens profile settings.
2. Updates vehicle or contact info.
3. System saves changes.

---

### Use Case 16: Upload Documents & Compliance
**Primary Actor:** Driver / Admin (shared use case)  
**Goal:** To upload and validate legal, insurance, and compliance documents.  
**Precondition:** Account must exist.  
**Postcondition:** Documents verified and stored.  

**Main Flow:**
1. Actor selects document upload option.
2. Uploads required files.
3. System verifies compliance.
4. Confirmation sent to Admin dashboard.