Initial information
---
In the CSV file, the attributes provided are:
- Name
- Sex
- Age
- Height
- Weight
- Team
- ~Games (When they participated)~
- Sport (What sport they participated in)
- Event (What events they participated in)
- Medal (whether they medalled or not, and if so, which medal)

Initial Thoughts
---
Nowhere in the specifications is mention of any other Olympics than the 2016 Summer, so that can be stricken.

The first 6 attributes are squarely things to care about under the Olympians table. 

Medals belong to Olympians, but they also belong to Events. Both Events and Olympians belong to Sports, which is a little uncomfortable philosophically but sound schematically. That said, perhaps in the future breaking out sports into its own table would be useful. For now, I'm going to keep it as a column on both Olympian and Event.

So, it seems reasonable to have three tables:
- Olympian
  - name
  - sex
  - age
  - height
  - weight
  - team
  - sport
- Event
  - name
  - sport
- OlympianEvent
  - eventId
  - olympianId
  - medal
