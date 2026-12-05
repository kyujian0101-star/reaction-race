# 反射神経レース (ReactionRace)

A reaction-time mini game for iOS with a racing-start theme.

## Features
- Race-start sequence: red lights light up one by one over a random 1.5–4.0 s, then lights out = GO — tap as fast as you can
- False-start detection (tapping before GO)
- Reaction time in milliseconds, measured on a monotonic clock (systemUptime)
- Best time, average of the last 10 attempts, and history — stored on-device as JSON
- Custom app icon included

## Tech
- SwiftUI (iOS 17+), Codable JSON persistence

## Status
Personal project. Not distributed — this repository is a showcase only.
