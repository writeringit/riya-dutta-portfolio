# Amor: Product Requirements Document
Status: draft, based on prototype V5 (December 2026)

## 1. Overview
Amor helps adults meet dates and friends through shared activity. Fitness is the way people connect, not an entry requirement.

## 2. Problem
- Dating apps often start with looks and stall in chat.
- Meeting a stranger raises safety concerns.
- Making friends in a new city is hard.
- Getting active alone is daunting.

## 3. Users (18+, all genders and orientations)
| User | Need |
|---|---|
| Active single | A partner with a similar lifestyle and pace |
| Beginner | Company without judgement |
| City newcomer | Local friends and things to do |
| Dating-app-fatigued | Fewer endless chats, more real meets |
| Safety-conscious | Control over who, when and where |

These personas are hypotheses that still need user research.

## 4. Goals and success metric
North Star: monthly members completing mutually confirmed, positive real-world meets.
Supporting: verification completion, first meet planned, match-to-meet rate, day-30 retention, incident resolution time.

## 5. Requirements
| Area | Requirement | Priority |
|---|---|---|
| Onboarding | 18+ confirmation, government ID, selfie, liveness, verified phone or email | P0 |
| Profile | Minimum 3 activities, preferred pace, text bio; audio and video optional | P0 |
| Discover | Dating and Friends modes, mutual preferences, like and pass | P0 |
| Chat | Only after a match; block and report; women write first in woman-man dating matches | P0 |
| Safety | SOS with confirmation, trusted contact, public meet places | P0 |
| Account | Log out, pause, cancel subscription and delete as separate actions | P0 |
| Events | Hosted events, one free solo walk, booking with companions | P1 |
| Calendar | Booked events and planned meets in one place | P1 |
| Pip | Guidance and icebreakers; never impersonates a person | P1 |
| Rewards | 25 points per completed meet; 100 unlock a ticket | P2 |

## 6. Business model
Free: profile, local discovery, chat, safety, one solo event. Amor Plus: ₹500 per 3 months for premium events and wider discovery; tickets extra.

## 7. Privacy principles
Verification data used only for verification; member data kept out of AI training. These are commitments to build, not features the prototype enforces.

## 8. Prototype vs production
| Capability | Prototype | Production needs |
|---|---|---|
| ID and liveness | Simulated | Verification provider |
| Chat encryption | Notice on screen only | Real end-to-end encryption |
| Screenshot blocking | Browser deterrent | Native app controls |
| SOS | Simulated | Alerts and escalation process |
| Payments | Simulated | Payment gateway |

## 9. Risks and open questions
- Cold start: launch city by city.
- Verification friction: should people preview events first?
- Premium events may hide the main differentiator behind a paywall.
- Who responds to a safety incident at a hosted event?
