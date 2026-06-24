# TripPilot Hà Giang — Day 20 Lab

## 1. Project Overview

**TripPilot Hà Giang** is an AI Travel Companion prototype for planning a **3 days 2 nights trip to Hà Giang**.

The product helps users create a safer and more realistic itinerary by:
- collecting minimum travel preferences,
- generating a personalized itinerary,
- explaining AI recommendations,
- detecting overloaded travel routes,
- warning users when data confidence is low,
- keeping the final decision under human control.

This project continues the **Day 18 prototype** and extends it with the **Day 20 analysis: Retention, Engagement & Habit Loop**.

---

## 2. Scenario

The main scenario is:

> A young traveler wants to plan a 3D2N self-guided trip to Hà Giang but is worried about scattered information, overloaded schedules, outdated homestay/restaurant data, and unsafe mountain routes.

---

## 3. Main Persona

The main persona is a young traveler aged 20–35 who:
- likes self-guided or small-group travel,
- has limited experience traveling in Hà Giang,
- wants a clear itinerary,
- cares about budget and safety,
- wants to stay in control of AI suggestions.

---

## 4. Day 18 Prototype Features

The original prototype includes:

1. **Onboarding**
   - explains what AI can and cannot do.

2. **Preference Setup**
   - asks about travel companion, budget, and travel style.

3. **AI Recommendation**
   - suggests homestay and route options.

4. **Explainability**
   - explains recommendation weights such as convenience, price, and view.

5. **Packed Route Recovery**
   - detects when the itinerary is too dense and suggests a safer version.

6. **Low Confidence Warning**
   - warns when restaurant/homestay data may be outdated.

7. **Act / Ask / Don’t Act**
   - defines what AI may do automatically, what requires user confirmation, and what AI must never do.

---

## 5. Day 20 Additions

The Day 20 version adds analysis for:

- Customer Retention Canvas
- Core Action
- Active User Definition
- Retention Metric
- Onboarding Audit
- Redesigned Onboarding → First Core Action
- Measurement Ladder
- North Star Metric
- Nature vs Nurture
- Hook Model
- Metric Tracking Requirement
- Demo Path

---

## 6. Core Action

The core action is:

> The user accepts or saves a personalized Hà Giang itinerary.

This action shows real value because the user receives:
- a clear itinerary,
- safer route planning,
- homestay/restaurant suggestions,
- risk warnings,
- recovery options,
- control over final decisions.

---

## 7. Active User Definition

A user is considered active in a week when they:

> accept, save, edit, or revisit at least one personalized itinerary.

Opening the app, logging in, or only reading onboarding is not counted as active usage.

---

## 8. Retention Metric

The main retention metric is:

> **Weekly Return-to-Plan Retention**

Formula:

```text
Users who return to edit / save / check an itinerary within 7 days
÷
Users who created their first itinerary
```

This metric fits the product better than DAU or D1 retention because travel planning is not a daily behavior.

---

## 9. North Star Metric

The North Star Metric is:

> **Number of personalized Hà Giang itineraries accepted or saved per week**

This metric reflects real customer value better than page views or app opens.

---

## 10. Key Tracking Events

The product should track:

- `onboarding_started`
- `expectation_confirmed`
- `preference_selected`
- `itinerary_created`
- `packed_route_detected`
- `packed_route_recovered`
- `itinerary_accepted`
- `itinerary_saved`
- `itinerary_reopened`

Tracking rules:
- Events are recorded only when the real action happens.
- Refresh or retry must not create duplicate events.
- Each event should include `session_id` or `user_id`, `timestamp`, `timezone`, and `plan_id` when relevant.
- The system should not collect unnecessary personal or payment data.

---

## 11. Submission

Submit one public link to the final prototype or presentation.

Suggested submission options:
- Canva presentation link
- Google Slides link
- GitHub Pages link
- Vercel / Netlify deployment link
- HTML file hosted online

---

## 12. Demo Path

Suggested demo structure:

1. Prototype Day 18 / Current State
2. Customer Retention Canvas
3. Core Action & Active User
4. Retention Metric
5. Onboarding Audit
6. Redesigned Onboarding
7. Measurement Ladder & North Star Metric
8. Nature vs Nurture & Hook Model
9. Metric Tracking Requirement
10. Final conclusion

---

## 13. Final Insight

TripPilot should not be measured by daily app opens.

The product creates value when users return at the right moment before a trip to check, adjust, accept, or save their travel plan.
