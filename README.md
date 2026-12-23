# Event Ticket Booking App

An Android app to discover places and events in a city and book tickets for them.

## Features

- Sign up and login with OTP
- Places, categories, things to do and upcoming events by city
- Place details with photos, activities and events
- Date and time slot selection
- Add-on services and cart total
- Payment with Razorpay
- My tickets, booking history and order details
- Edit profile, feedback and support query
- UI screens for partners and staff

## Tech stack

- **Languages:** Kotlin, Java
- **UI:** XML layouts, View Binding, Navigation component, Material Components
- **Networking:** Retrofit, OkHttp, Gson
- **Images:** Glide
- **Payments:** Razorpay Android SDK
- **Storage:** SharedPreferences

## Architecture

- Bottom navigation with one Activity and separate Fragments for home, tickets and profile.
- Detail and booking flows open in their own Activities, with bottom sheets for filters and time slots.
- One Retrofit service holds the API calls, with Kotlin data classes for requests and responses.
- RecyclerView adapters send clicks back to the screen through listener interfaces.

## Source code

The source code is private. I can explain the design and my work on this app in an interview.
