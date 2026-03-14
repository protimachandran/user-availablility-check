# User Availability Checker (Angular 20)

## Overview
A demo Angular 20 feature that checks username availability with reactive forms, signals, and RxJS.

## Features
- Standalone component architecture
- Reactive form input with debounce
- Async uniqueness check with simulated backend
- Clear state feedback: Idle, Checking..., Available, Taken

## Architectural Decisions
- **Signals**: Used for state feedback instead of NgRx for simplicity.
- **Standalone Components**: Aligns with Angular’s modern best practices.
- **RxJS**: Operators like `debounceTime` and `switchMap` ensure efficient API simulation.

## Run
```bash
npm install
ng serve
