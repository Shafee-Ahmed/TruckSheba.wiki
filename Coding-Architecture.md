# MVC Architecture for TruckSheba Next.js Application

## Overview
TruckSheba is built with **Next.js 14+** using the **App Router** with an MVC-inspired architecture. We leverage Next.js's file-based routing while maintaining separation of concerns through Models, Controllers, and modular components.

## Folder Structure
![WhatsApp Image 2025-12-02 at 1 55 54 PM](https://github.com/user-attachments/assets/5eb85313-1229-4b42-8937-f64893c11746)

## Why MVC in Next.js Over MVVM

### Why MVC Pattern in Next.js:
1. **Server Components First Approach**
   - Next.js 14 emphasizes server components by default
   - Perfect for MVC's server-side logic (route optimization, compliance checks)
   - Server Actions replace traditional controller methods

2. **App Router Structure**
   - File-based routing naturally organizes views
   - Layouts and templates fit MVC's View layer
   - Route handlers serve as API controllers

3. **Hyrend Architecture**
   - Mix server components (Models/Controllers) with client components (View interactions)
   - Progressive enhancement with client-side interactivity where needed

4. **Data Fetching Patterns**
   - Server components handle data fetching (Model layer)
   - Route handlers process API requests (Controller layer)
   - Client components manage UI state

### Why Not MVVM/Full Client-Side SPA:
- **SEO Critical**: Logistics platforms need search engine visibility
- **Initial Load Performance**: Server rendering is faster for content-heavy pages
- **Complex Server Logic**: Business logic belongs on the server
- **Admin Dashboard Simplicity**: Form submissions don't need reactive bindings

## MVC Implementation in Next.js

### Model Layer (Server Components & Services)
```typescript
// app/lib/models/Vehicle.ts
export class VehicleModel {
  static async findAvailable(category: string) {
    // Database logic
  }
}

// app/lib/services/RouteService.ts
export class RouteService {
  static optimizeRoute(points: Location[]) {
    // Algorithm implementation
  }
}

// app/booking/page.tsx (Server Component)
import BookingController from '@/app/lib/controllers/BookingController';


export default async function BookingPage() {
  const vehicles = await BookingController.getAvailableVehicles();
  return <BookingView vehicles={vehicles} />;
}
// app/api/booking/route.ts (Route Handler)
export async function POST(request: Request) {
  const data = await request.json();
  const result = await BookingController.createBooking(data);
  return Response.json(result);
}

// Server Action in component
'use server';
export async function createBooking(formData: FormData) {
  // Controller logic
}

User → /booking/page.tsx (View) → Server Action (Controller) → VehicleModel → DB
     ← Response with data ← BookingController.process() ←