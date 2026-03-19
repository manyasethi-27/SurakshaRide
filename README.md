# SurakshaRide
Guidewire DevTrails Hackathon Project 2026

## Inspiration
India’s delivery partners are the backbone of the digital convenience economy, yet their income is highly vulnerable to disruptions they cannot control. Heavy rain, floods, extreme heat, severe pollution, local curfews, and sudden zone shutdowns can reduce their working hours and cut a significant portion of their weekly earnings. We were inspired to build a safety net specifically for gig workers so they do not bear the full financial loss during such events. Our goal was to create a simple, AI-powered insurance platform that protects income, not vehicles or health, and works in a way that matches the real weekly earning cycle of delivery workers.

## What it does
SurakshaRide is an AI-enabled parametric insurance platform designed for platform-based delivery partners. The platform offers weekly income protection against external disruptions that prevent workers from completing deliveries.

The system:
- onboards delivery workers through a simple persona-based flow
- calculates a dynamic weekly premium using AI-based risk profiling
- monitors disruption triggers such as extreme weather, high pollution, floods, and local access restrictions
- automatically initiates claims when predefined parametric conditions are met
- validates claims using anomaly checks, location consistency, and duplicate claim prevention
- processes simulated instant payouts through a mock payment workflow
- provides dashboards for both workers and admins

This directly addresses the need for loss-of-income protection for delivery workers while keeping the process fast, transparent, and low-friction. :contentReference[oaicite:1]{index=1}

## How we built it
We designed the solution around the core requirements in the problem statement: AI-powered risk assessment, intelligent fraud detection, parametric automation, weekly pricing, and payout processing. 

Our workflow includes:
1. **Worker onboarding**  
   The user selects their delivery category, operating zone, work hours, and average weekly income.

2. **AI-based risk profiling**  
   A lightweight ML/rule-based model estimates disruption risk using hyperlocal factors such as rainfall probability, pollution level, flood-prone zones, and historical disruption frequency.

3. **Weekly premium generation**  
   Based on the risk score, the platform generates a weekly premium and coverage amount aligned with the worker’s expected weekly earnings.

4. **Parametric trigger monitoring**  
   The system continuously checks weather and disruption data using external APIs or mocked feeds. When thresholds are crossed, a claim event is triggered automatically.

5. **Fraud detection**  
   We validate the worker’s recent activity, location consistency, timing, and prior claim history to flag suspicious or duplicate claims.

6. **Instant payout simulation**  
   Approved claims are processed through a mock payment gateway to simulate immediate transfer of protected income.

7. **Analytics dashboard**  
   The worker dashboard shows active weekly coverage, protected earnings, and payout history. The admin dashboard shows risk patterns, triggered claims, fraud flags, and weekly loss analytics.

## Challenges we ran into
One major challenge was designing the platform around **income loss only** while avoiding accidental overlap with health, accident, or vehicle repair insurance. Another challenge was defining realistic parametric triggers that are simple, measurable, and fair for workers. We also had to balance fast automated claims with fraud prevention, especially for edge cases like GPS inconsistency, repeated claims, or manipulated disruption reports.

It was also challenging to create a weekly premium model that stays affordable for gig workers while still reflecting changing environmental risk factors.

## Accomplishments that we're proud of
We are proud that our solution aligns closely with the hackathon’s core requirements:
- weekly pricing tailored to gig workers
- automated parametric claim triggering
- AI-based premium calculation
- fraud detection mechanisms
- payout simulation
- worker and insurer dashboards

We are also proud of building the product around a very specific and underserved user group: delivery workers whose income can vanish because of events completely outside their control.

## What we learned
Through this project, we learned how parametric insurance differs from traditional claims-based insurance. We explored how AI can support both risk assessment and fraud detection in practical product workflows. We also learned how important it is to design for simplicity and trust when building for gig workers, especially in products related to finance and insurance.

Beyond the technical side, we learned how to translate a problem statement into a focused, user-centered solution with measurable triggers, practical automation, and business relevance.

## What's next for SurakshaRide
In the next phase, we plan to strengthen automation and protection by:
- adding more disruption triggers such as app outages, traffic lockdowns, and sudden zone closures
- improving the AI model with historical disruption and earnings data
- making fraud detection more robust using pattern analysis and anomaly scoring
- integrating a richer admin dashboard for predictive claim trends
- improving the payout experience through a more realistic sandbox payment integration

Our long-term vision is to make income protection accessible, transparent, and instant for every delivery partner working in high-risk environments.
