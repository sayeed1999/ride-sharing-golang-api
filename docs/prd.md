# PRD: Ride sharing

## 1. Overview
- Problem: People in a city need a simple way to get a car ride and pay in cash, while drivers need a separate app to find nearby rides and collect that cash.
- Target user: Customers who want a ride from their current place, and drivers whose licence and vehicle are already verified outside these apps.
- Platform: android, ios
- Pitch: Two mobile apps — one to request a cash ride, one to accept it and collect payment at drop-off.

## 2. Goals and non-goals
- Goals (max 3): Let a customer request a cash car ride to a chosen drop-off; let a nearby driver accept, pick up, and complete that ride; let both settle the shown cash amount at drop-off.
- Non-goals: Cards or wallets; ratings, chat, or surge pricing; a combined customer-and-driver app; in-app driver licence signup; trip history, profiles, or menus beyond the ride flow.

## 3. Roles
- Customer: A person using the customer app to sign in, request a ride, and pay the driver in cash.
- Driver: A person using the driver app to sign in, go online, accept nearby rides, and collect cash at drop-off.

## 4. Requirements
- R-01 Sign in as a customer [MVP] [MUST] [APPROVED]
- R-02 Sign in as a driver [MVP] [MUST] [APPROVED]
- R-03 Choose a drop-off [MVP] [MUST] [APPROVED]
- R-04 Request a ride at the cash fare [MVP] [MUST] [APPROVED]
- R-05 Go online for nearby rides [MVP] [MUST] [APPROVED]
- R-06 Accept a ride request [MVP] [MUST] [APPROVED]
- R-07 See the assigned driver [MVP] [MUST] [APPROVED]
- R-08 Pick up the customer [MVP] [MUST] [APPROVED]
- R-09 Ride to the drop-off [MVP] [MUST] [APPROVED]
- R-10 Pay the driver in cash [MVP] [MUST] [APPROVED]

## 5. Key journeys
- J-01 Take a cash ride: R-01 -> R-03 -> R-04 -> R-07 -> R-08 -> R-09 -> R-10
- J-02 Complete a cash ride as a driver: R-02 -> R-05 -> R-06 -> R-08 -> R-09 -> R-10

## 6. Out of scope
- Cards, mobile wallets, or any payment other than cash to the driver
- Ratings, tips, chat, or in-app messages
- Surge pricing or multiple vehicle types beyond the single Car option shown
- One combined app for both roles
- Customer creating an account with a password, or any sign-in other than a Bangladesh mobile number and SMS code
- The existing product's different sign-in for this MVP
- Driver self-serve signup or uploading a licence and vehicle papers in the app
- Creating or verifying driver accounts inside these apps (the team does that before first sign-in)
- Account recovery other than resending the SMS code
- Saved places beyond the recent drop-off shown on home
- Customer or driver profile, trip history, or the home menu (unused in MVP)
- Opening an external maps app for turn-by-turn directions
- Customer cancelling after the trip has started
- Driver cancelling after the trip has started
- Expiring a request if no driver accepts in time
- Admin tools for verifying drivers
- Matching any driver in an open pool instead of a few nearby drivers
- Skipping arrived-at-pickup and going straight from accepted to starting the trip
- A real pricing rule; fare, distance, and time stay a fixed sample for MVP

## 7. Open questions
- None
