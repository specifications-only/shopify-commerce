# icalendar — Recurrence validation

[lib/icalendar/values/recur.rb](https://github.com/icalendar/icalendar/blob/0db4f2c431b37eedc217ddba5a2ad4b11ef34188/lib/icalendar/values/recur.rb)

Recurrence values require frequency and reject simultaneous until and count. Serialization includes only present rule components. Calendar time needs more than a fixed duration.

**Design consequence.** Validate bounded recurrence and keep the original civil anchor to prevent month-end drift.
