![Artur — Senior Software Engineer](./arctic.svg)

## Backend engineering

I’m interested in how services behave when requests overlap, messages arrive twice, or a database goes offline.

### Calendar · In progress

I’m designing a scheduling service in Go. One question guides the design: **if you move a meeting just as a reminder is queued, how do we keep the old reminder from going out?**

| Area | Design plan |
| --- | --- |
| Event API | Create and reschedule events, then query them by day, week or month with Go and PostgreSQL. |
| Reminders | Use Kafka to deliver notifications and track which reminders have already been sent. |
| Attachments | Store meeting files in Amazon S3 and keep their metadata in PostgreSQL. |
