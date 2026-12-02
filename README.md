# Hydrated-Hub — IoT water station monitor (Flutter + Supabase)

> A mobile app for coin-operated water stations: live water level, coins
> collected, and alerts — without anyone checking on site.
>
> 🔒 **Source code is private** (thesis commission). This repository is a
> public showcase: what was built, how, and my part in it. A code walkthrough is
> available on request.

![Hydrated-Hub app screens](screenshots/hydrated-app.webp)

## The problem

Coin-operated water stations had no way to report how much water was left or
how much money had been collected without someone checking in person.

## What we built

- **Hardware** (built by a teammate) — an ESP32 dispenser with an ultrasonic
  water-level sensor and a coin acceptor
- **Mobile app (Flutter)** — home dashboard with an animated water glass and
  level, status indicator and revenue graph; analytics with sales charts;
  notifications for successful payments and low water; profile; login
- **Backend** — Supabase (wired up by a teammate): water level, litres, coins, sales and notifications
- **Offline handling** — a connection overlay when the network drops

It started as an **Expo / React Native prototype** (Firebase auth + Firestore,
Oct 2024) and was rebuilt in **Flutter + Supabase** (Jan–May 2025) — the Flutter app is the final version.

## My role

**Mobile developer (IoT app)**. From my commits:

- built the Expo prototype with Firebase authentication and Firestore
- built the entire Flutter interface in one delivery (193 files: "fully working UI of the Hydrated-Hub
  application") and later the container fixes and connection overlay

Team project: 2 contributors on the Flutter app.

## Stack

Flutter · Dart · Supabase · fl_chart · connectivity_plus ·
(prototype: Expo, React Native, Expo Router, NativeWind, Firebase) · IoT hardware

## Evidence

| | |
|---|---|
| Private repositories | Expo prototype (Oct 2024), Flutter app (Jan → May 2025) |
| Commits | Flutter app: 11 total, 2 by me (incl. the full UI); prototype: 2, both mine |

## Screenshots

| | |
|---|---|
| ![Dashboard: water level and coin count](screenshots/hy1.webp) | ![Hardware components](screenshots/hy2.webp) |
