SurakshaRide

Guidewire DevTrails Hackathon Project 2026

Inspiration

India’s delivery partners are the backbone of the digital convenience economy, yet their income is extremely fragile. External disruptions like heavy rain, floods, pollution spikes, and sudden lockdowns can instantly reduce their working hours and earnings without any fault of their own.

We built SurakshaRide to act as a financial safety net not for vehicles or health, but for income itself. Our goal is to protect weekly earnings in a way that matches how gig workers actually live and work.

What it does

SurakshaRide is an AI-powered parametric insurance platform designed specifically for delivery partners.

The system:

onboards delivery workers through a simple persona-based flow

calculates dynamic weekly premiums using AI-driven risk profiling

monitors real-world disruption triggers such as weather, pollution, floods, and access restrictions

automatically initiates claims when predefined parametric conditions are met

detects fraud using anomaly detection and anti-spoofing techniques

processes simulated instant payouts through a mock payment workflow

provides dashboards for both workers and administrators

This ensures fast, transparent, and low-friction income protection while maintaining system integrity through fraud-aware automation.

How we built it

We designed the solution around five core pillars: risk intelligence, automation, fraud prevention, fairness, and speed.

Worker onboarding
The user selects their delivery category, operating zone, work hours, and expected weekly income.

AI-based risk profiling
A lightweight ML and rule-based model estimates disruption risk using hyperlocal factors such as rainfall probability, pollution levels, flood-prone zones, and historical disruption frequency.

Weekly premium generation
Based on the calculated risk score, the system generates a weekly premium aligned with the worker’s expected earnings and environmental risk.

Parametric trigger monitoring
The platform continuously monitors disruption data using APIs or simulated feeds. When predefined thresholds are crossed, claims are automatically triggered without manual intervention.

Adversarial defense and anti-spoofing
To address coordinated fraud and GPS spoofing, we implemented a multi-layer defense system:

Differentiation engine
Distinguishes genuine workers from spoofed users by analyzing movement consistency, zone history, timestamp continuity, and unrealistic location jumps.

Multi-signal fraud detection
Goes beyond GPS by analyzing:

device behavior patterns

activity timelines

delivery consistency signals

repeated claim patterns

anomaly clustering to detect coordinated fraud groups

Fair verification workflow
Ensures genuine users are not penalized:

low-risk claims are auto-approved

medium-risk claims are flagged for lightweight verification

high-risk claims are escalated for review

Instead of rejection, suspicious claims are marked as under review, allowing correction and continuous system learning.

Instant payout simulation
Approved claims are processed immediately using a mock payment gateway to simulate real-time transfers.

Analytics dashboard
The worker dashboard displays coverage status, protected earnings, and payout history. The admin dashboard provides insights into claim trends, fraud flags, and risk analytics.

Challenges we ran into

One major challenge was designing the platform around income loss only while avoiding overlap with traditional insurance categories such as health or vehicle coverage. Another challenge was defining parametric triggers that are both simple and fair.

We also had to balance instant automated claims with strong fraud prevention, especially in cases involving GPS inconsistency, repeated claims, and coordinated spoofing attempts.

Additionally, designing a weekly premium model that remains affordable while reflecting dynamic environmental risks required careful calibration.

Accomplishments that we're proud of

We are proud that our solution aligns closely with the hackathon’s core requirements:

weekly pricing tailored to gig workers

automated parametric claim triggering

AI-based premium calculation

adversarial fraud detection and anti-spoofing mechanisms

instant payout simulation

worker and admin dashboards

We are especially proud of building a system for a highly underserved group whose income is directly impacted by external conditions.

What we learned

Through this project, we learned how parametric insurance differs from traditional claims-based systems. We explored how AI can be applied to both risk assessment and fraud detection in real-world workflows.

We also understood the importance of designing for trust, simplicity, and fairness when building financial systems for gig workers. Additionally, we learned how to design systems that remain reliable even under adversarial conditions.

What's next for SurakshaRide

In the next phase, we plan to:

expand disruption triggers to include app outages, traffic lockdowns, and platform-level failures

improve AI models using historical disruption and earnings data

strengthen fraud detection using behavioral pattern analysis and anomaly scoring

enhance the admin dashboard with predictive analytics

integrate a more realistic payout system using sandbox payment infrastructure

Our long-term vision is to make income protection accessible, transparent, and instant for every delivery partner working in high-risk environments.
