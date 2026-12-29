# QuoteWise: project context

## About the project
- **Title:** An Intelligent Quotation Comparison and Recommendation System for Home-Repair Services
- **Student:** M. J. M. Arkam (ID 2625614), BSc (Hons) Computer Science, University of Bedfordshire
- **Supervisor:** Pubudu Nallaperuma
- **Type:** final-year individual project, assessed. Final submission is due at the end of March 2027.
- **Context:** Sri Lanka. Home-repair quotes (plumbing, electrical, carpentry, painting, masonry) are usually given verbally or as handwritten notes, so they are hard to compare fairly.

## How to help me (important)
This app is assessed as my own work, and I will have to explain it in a viva or demo.
- Explain concepts before writing code, and show small examples rather than whole features.
- Let me write or change the code myself where possible, then review it and point out mistakes.
- Keep code simple and readable, with short comments, so I can explain every part.
- Remind me to commit to GitHub after each step.

## Tech stack (fixed by the approved proposal)
- Flutter 3.41.4 / Dart, targeting **Android and web**. Windows is not needed, and the Visual Studio warning in `flutter doctor` can be ignored.
- Firebase project: **quotewise-385cb**, owned by arkam7582@gmail.com.
  - Firebase Authentication: Email/Password, enabled.
  - Cloud Firestore: Standard edition, location asia-south1 (Mumbai). Currently in **test mode**, which expires after 30 days and must be replaced with secure, role-based rules before user testing.
  - Cloud Storage: NOT set up yet, because it needs the Blaze plan. Photo upload is optional, so decide later.
- Packages added: firebase_core, firebase_auth, cloud_firestore.
- `lib/firebase_options.dart` was generated with `flutterfire configure` (android and web).
- Project folder: `C:\projects\quotewise`. GitHub repository: arkxm7582-cyber/quotewise (private).
- OS: Windows 11, PowerShell. Developer Mode is on.

## Setup status
Done: Flutter, Android Studio and the SDK licences, Node.js, the Firebase CLI, FlutterFire, the Firebase project, Auth, Firestore, Firebase initialised in `main.dart`, first GitHub push.

## Users and roles
- **Customer:** posts a repair request, receives quotes, compares and ranks them, and chooses one.
- **Provider:** sees requests in their category and area, and sends structured quotes.
- **Administrator:** in the approved proposal. Confirm with the supervisor whether it is still in scope.

## Features (the approved proposal is the source of truth)
1. Role-based sign-up and login. Users must be verified to reduce scams.
2. Repair request: text description, category, location (one of the 25 Sri Lankan districts), and an optional photo.
3. Providers see requests filtered by category and area.
4. Structured quotation form: labour cost, itemised materials, transport and other costs, completion time (days), warranty (months), scope (what is included), exclusions, whether materials are included, and service coverage.
5. Validation and missing-detail warnings on quotes.
6. Side-by-side comparison of quotes in the same format, with the best value in each row highlighted.
7. **Ranking**, which is the core research feature:
   - The customer sets preference sliders from 1 to 5 per criterion. Weights are normalised so they sum to 1.
   - Each criterion is **min-max normalised** across the quotes for one request. Cost criteria are inverted, so lower cost scores higher.
   - Suitability score: **S = Σ wⱼ × nⱼ**
   - Missing values are scored 0 and shown to the customer.
   - Default weights are highest for warranty and completion time, because the survey found warranty was chosen by 18 of 29 customers, time by 14 and price by 8.
   - Recalculate the ranking when the weights change.
8. **Price-deviation analysis:** with 5 or more comparable prices, modified z-score M = 0.6745 × (x − median) / MAD. If |M| > 3.5, label the quote "requires review" (Iglewicz and Hoaglin, 1993). With fewer than 5 prices, show only the % difference from a reference price. Use neutral wording only: never call a quote unfair, fraudulent or poor. The UI shows a price meter: Too low / Low / Mid / High / Too high.
9. **Explanations:** plain text naming the biggest contributing factors and the main weakness, for example "Strong warranty", "Price is Mid". The ranking is a guide, not a guarantee.
10. Record the customer's chosen quote.
11. Language support: Sinhala, Tamil and English. Planned, so build with localisation in mind.
- **Out of scope / future work:** payments, chat, live tracking, machine-learning ranking, map of nearby providers.

## Code structure guidance
- Keep the ranking logic, the normalisation and the price-deviation logic in **separate, pure Dart files** (for example `lib/logic/ranking.dart` and `lib/logic/price_deviation.dart`), with no Flutter or Firebase imports, so they can be unit tested.
- Use separate layers: UI (screens and widgets), services (Firebase access), models (data classes), logic (algorithms).

## Draft Firestore collections (to be designed in detail)
users, providers, requests, quotations, referencePrices, selections.

## Sprint plan (Agile)
- Now to 10 January: requirements and system / database design.
- Sprint 1 (10–31 January): registration, login, dashboard, repair requests.
- Sprint 2 (31 January–21 February): quote submission and comparison.
- Sprint 3 (21 February–10 March): ranking, price deviation, explanations.
- Testing:
  - Unit tests for ranking, normalisation, deviation and validation.
  - Integration tests with Firebase.
  - Usability tests with 5–8 users.
  - Algorithm evaluation against expert or provider rankings and a lowest-price baseline, using Spearman's rho and Kendall's tau on a **labelled simulated dataset of 20–25 quotes**.
- 18–31 March: fixes, final report, demo.

## UI design
A Figma prototype exists with 19 screens:
- Welcome / choose role
- Customer and provider login and sign-up
- Customer: home, new request, request sent, quotes received, compare side by side, best match (ranked), quote detail, quote accepted, profile
- Provider: requests list, request details, send quote, quote sent, profile

Style: clean, simple, primary blue (#2F5BEA), large buttons and short text, because many users are parents, elders and providers who find apps hard to use.

## Survey findings (43 responses: 29 customers, 14 providers)
- 52% of customers found comparing quotes hard or very hard.
- 16 of 29 customers got handwritten quotes, and 9 of 14 providers give them.
- 59% of customers felt prices were high or too high.
- 90% of customers and 71% of providers would or might use the app.
- Main provider barrier: the app may be hard to use (6 of 14). Customer worries: cost (8) and workers not replying (6).
