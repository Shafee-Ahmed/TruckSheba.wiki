# Project Flow Design — TruckSheba

## 1. Team and Title Details
- **Project title:** TruckSheba
- **Team members:**
  - Sadat — @SadatRahin — UI, Usage
  - Shafee Ahmed — @Shafee-Ahmed — Overview, Flow
  - Ibnul Labib — @labib334 — Assets, Images
  - Shadman Shakib Shaan — @shakib02265 — Asset, Images
  - Usama Ifaj Nafiue — @nafiue12 — Flow  

## 2. Overview of the project
 
TruckSheba is a digital platform that connects truck drivers (acting like Uber drivers) with companies or individuals that need to transport goods. 
**Target platform:** Web / Mobile / PC
**Visual style:** Minimal  
## 3. Project flow screens and flow
**Screens:**  
- Homepage
<br><img src="Resource/Image/homepage.jpg" alt="TruckSheba Screen Flow" width="600" height="400"/>  
- Main Menu  
<br><img src="Resource/Image/MainMenu.jpg" alt="TruckSheba Screen Flow" width="600" height="400"/> 
 
- Login / Register
<br><img src="Resource/Image/login.jpg" alt="TruckSheba Screen Flow" width="600" height="400"/>  
  

- Payment / Options 
<br><img src="Resource/Image/Payment.jpg" alt="TruckSheba Screen Flow" width="600" height="400"/> 
- Bookings / Cancellaition 
<br><img src="Resource/Image/Booking.jpg" alt="TruckSheba Screen Flow" width="600" height="400"/> 

- Flow Diagram

<br><img src="Resource/Image/DFD.jpg" alt="TruckSheba Screen Flow" width="600" height="400"/> 

## 4. User Interface
- **Homepage**  
  - Displays TruckSheba logo and tagline.  
  - Central **“Get Started”** button.  
  - Language selector at the bottom.  

- **Login / Sign Up**  
  - Fields: Email/Phone, Password.  
  - Options: *Login*, *Register*, *Forgot Password*.  

- **Dashboard**  
  - **Shipper View:** Create Booking, Track Shipment, Booking History.  
  - **Driver View:** Available Jobs, Active Trip, Earnings.  
  - Notification icon for alerts.  

- **Booking Screen**  
  - Inputs: Pickup, Drop, Goods Type, Weight/Volume.  
  - Map preview with route.  
  - **Confirm Booking** button.  

- **Trip Screen**  
  - Live GPS map with truck location.  
  - Estimated Time of Arrival (ETA).  
  - Buttons: *Cancel Trip*, *Support*.  

- **Payment Screen**  
  - Displays trip fare and payment options (Cash on Delivery / Online).  
  - Success notification with confirmation message.  

---

## 5. Usage (Mechanics / Flows)
- **Login Flow**  
  - Valid login → Redirect to Dashboard.  
  - Invalid login → Show error message.  

- **Booking Flow (Shipper)**  
  1. Enter Pickup & Drop location, Goods details.  
  2. System searches nearest driver.  
  3. Driver accepts or declines.  
  4. If accepted → Booking confirmed.  

- **Trip Flow**  
  - Driver starts trip → Shipper tracks live location.  
  - Trip ends when delivery is marked complete.  
  - Shipper gets notification of completion.  

- **Payment Flow**  
  - Fare displayed after trip.  
  - Payment by COD or Online.  
  - On success → Confirmation shown & added to History.  

- **Driver Flow**  
  - Driver can accept/decline job offers.  
  - On trip completion, earnings updated.  

---

## 6. Assets
**Images:**  
- `logo.png` — TruckSheba logo  
- `background.png` — Homepage/Login background  
- `icons/booking.png` — Booking button icon  
- `icons/trip.png` — Trip tracking icon  
- `icons/payment.png` — Payment confirmation icons  
- `flowchart.png` — Project flow diagram  

**Sounds:**  
- `notif_booking.mp3` — New booking alert  
- `notif_confirm.mp3` — Payment confirmation  
- `notif_error.wav` — Error / invalid action  

