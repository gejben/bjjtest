# System Description — React + Ionic + Capacitor + MUI

## Purpose
Deliver a **club app** that combines public information (website‑inspired) with a **member portal** backed by **Zoezi**. Mobile‑first responsive web UX packaged to stores via Capacitor. Strong “app‑like” feel.

## Core Features (phaseable)
**Public**
- Home, Programs/Disciplines, Kids & Youth, Staff, Contact, FAQ/Policies
- Public Schedule (read‑only snapshot)

**Member**
- **BankID login via Zoezi (hosted)** → session in our app
- **My Membership**: view membership; manage where API permits (freeze, invoices/history)
- **My Bookings**: list, **book/cancel**, **show counts only** (no attendee names)
- **Add Autogiro**: deep‑link/hosted flow via Zoezi Pay (API‑dependent)
- **Notifications/Messages** to user groups (email/SMS via Zoezi; push via our app later)
- **Belt/Stripe support**: modeled via Zoezi tags/groups or custom model in our DB
- **Competition Calendar** + **Other Events Calendar**
- **Door Unlock** button — **placeholder** (real access provider later)

## Architecture
- **UI/Navigation**: Ionic React shell (IonApp, IonRouterOutlet, IonTabs) + **Material UI** components inside views
- **State**: React Query (SWR caching); global auth/session context
- **Integration**: Zoezi public/member API (version pinned); our backend proxy for secure calls
- **Auth**: Hosted Zoezi login (BankID) → backend token exchange → short‑lived session in app
- **Packaging**: Capacitor (iOS/Android); PWA optional

## App‑feel Principles
- Native‑like navigation (tabs + stack), gestures, haptics (Capacitor)
- Skeleton loaders, pull‑to‑refresh, optimistic updates
- Responsive breakpoints for phone‑first; desktop layout scales gracefully

## Roadmap (high level)
- **v0.1** Public skeleton + member login shell + schedule (read) + Door Unlock placeholder
- **v0.2** My Bookings (book/cancel; counts only) + My Membership (read)
- **v0.3** Notifications MVP (in‑app feed) + calendars + belt/stripe listing
- **v1.0** Push notifications + autogiro flow + polish & store submission

Updated: 2025-09-16
