# PRD: Ride sharing

## 1. Overview
- Problem: People in a city need a simple way to get a car ride and pay in cash, while drivers need a separate app to find nearby rides and collect that cash, and the team must approve a driver before they can take rides.
- Target user: Customers who want a ride from their current place, drivers who take those rides after the team approves them, and a team member who approves pending drivers.
- Platform: android, ios, web
- Pitch: Two mobile apps for cash rides, plus a simple team tool to approve drivers by hand.

## 2. Goals and non-goals
- Goals (max 3): Let a customer request a cash car ride to a chosen drop-off; let a nearby approved driver accept, pick up, and complete that ride; let both settle the shown cash amount at drop-off.
- Non-goals: Cards or wallets; ratings, chat, or surge pricing; a combined customer-and-driver app; in-app licence or vehicle-paper upload; a large operations suite; trip history, profiles, or menus beyond the ride flow.

## 3. Roles
- Customer: A person using the customer app to sign in, request a ride, and pay the driver in cash.
- Driver: A person using the driver app. Only a verified driver can sign in fully, go online, accept, and complete rides.
- Admin: A person on the team who approves pending drivers by hand so they can take rides.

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
- R-11 Block unverified drivers from rides [MVP] [MUST] [APPROVED]
- R-12 Approve a driver by hand [MVP] [MUST] [APPROVED]

## 5. Key journeys
- J-01 Take a cash ride: R-01 -> R-03 -> R-04 -> R-07 -> R-08 -> R-09 -> R-10
- J-02 Complete a cash ride as a driver: R-02 -> R-05 -> R-06 -> R-08 -> R-09 -> R-10
- J-03 Get approved to take rides: R-11 -> R-12 -> R-02

## 6. Out of scope
- Cards, mobile wallets, or any payment other than cash to the driver
- Ratings, tips, chat, or in-app messages (including chat with the helpline)
- Surge pricing or multiple vehicle types beyond the single Car option shown
- One combined app for both customer and driver
- Customer creating an account with a password, or any sign-in other than a Bangladesh mobile number and SMS code
- The existing product's different sign-in for this MVP
- Driver self-serve signup or uploading a licence and vehicle papers in the app
- Account recovery other than resending the SMS code
- Saved places beyond the recent drop-off shown on home
- Customer or driver profile, trip history, or the home menu (unused in MVP)
- Opening an external maps app for turn-by-turn directions
- Customer cancelling after the trip has started
- Driver cancelling after the trip has started
- Expiring a request if no driver accepts in time
- A large operations suite (reject, suspend, notes, bulk actions, or anything beyond approving a pending driver)
- Matching any driver in an open pool instead of a few nearby drivers
- Skipping arrived-at-pickup and going straight from accepted to starting the trip
- A real pricing rule; fare, distance, and time stay a fixed sample for MVP

## 7. Open questions
- None
