Garret Godwin

# Project 5 — Individual meeting record

**Group:** 1

**Meeting date:** Tuesday, December 1, 2026 | 11:00AM - 12:00PM

**Attendees:** Jada, Amairah

## Topics for the meeting

- Progress report on the native iPhone and Android app.
- Issues with the Expo SDK and local Node.js version.
- Product backlog status and ownership updates.


## My status notes for the meeting

I used Codex to generate and refine the React Native implementation. My focus is the building and room data from my Project 2 backend assignment. I used the existing BCB directory to support the search and floor map, and brought my Settings prototype into the native app. After updating the project to SDK 58 and running Metro with Node 22, I confirmed the app runs through Expo Go on both my iPhone and my Android phone. Both platform bundles exported successfully.

## Product backlog status for discussion

| PBI | Status | Sprint | Estimate | Assigned | Reviewer |
| --- | --- | --- | --- | --- | --- |
| Package the BCB building, floor, and room directory for the Expo app | Implemented | 5 | Not recorded | Garret Godwin | Pending |
| Connect search and room selection to the clean map | Implemented | 5 | Not recorded | Garret Godwin | Pending |
| Implement Settings and saved rooms | Implemented | 5 | Not recorded | Garret Godwin | Pending |
| Verify both native platforms | Confirmed on physical iPhone and Android phones through Expo Go | 5 | Not recorded | Garret Godwin | Pending |

The topics above are a proposed agenda and the status notes are an individual work record. Add the actual attendance, discussion, decisions, and next meeting date after confirming them.

## Future work
- Outdoor location assistance. Use the phone's location to show where users are on campus and guide them to the Billy C. Black Building
- Indoor wayfinding. Let users select a building entrance as their starting point and follow the floor map to a room.  This gives them a way to navigate when GPS is unreliable indoors.
- Accessible routes. Offer step-free directions and makr accessible entrances and elevators as more floors are added.
- Manual fallback. Keep building search and floor maps available when users decline location access or lose their signal.