Three types:
- Cold
	- Unobserved for a long time, stored as last known state/time
	- Converted through kepler approximation to a `Loose` track
- Loose
	- Actual true Kalman tracking
	- Position is integrated every frame
	- Converted to `Attached` if estimated state gets close to real state
	- Converted to `Cold` if unobserved for a long time and covariance gets large enough
- Attached
	- Position is **not** integrated every frame, instead an offset from the real position is stored
	- Offset drifts over time, increasing/decreasing based on covariance
	- Converted to `Loose` if the entity does an engine burn
	- Converted to `Cold` if unobserved for a long time

Note: `Cold` and `Attached` types were briefly implemented, but the concept was dropped, see [[ImplementationDetails/devlog/2026/October]] (Weds 14th). Kalman propagation turns out to be very very cheap and also extremely accurate, so the extra complexity of Cold/Attached modes wasn't paying off.