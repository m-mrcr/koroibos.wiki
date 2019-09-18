**Story 1**
```
Olympians.find_all({
  attributes: ['name', 'team', 'age'],
  include: [
  { 
    model: Sports,
    as: 'Sport'
  },
  {
    model: OlympianEvents,
    as: 'total_medals_won',
    where: { medal: { $not: null } }
  }]
}
```

**Story 2**
```
Olympians.min('age')
```

**Story 3**
```
Olympians.max('age')
```

**Story 4**

This will be more complicated than one call, as I state in the user story. I will make functions for all these calls, and then call the functions to build the response.

Total Competing Olympians
```
Olympians.count()
```
Average Weight Among Olympians Who Are Male
```
Olympians.findAll(
  - where sex: 'm'
  - group by m
  - average weight
```
Average Weight Among Olympians Who Are Female
```
Olympians.findAll(
  - where sex: 'f'
  - group by f
  - average weight
```
Average Age Among All Olympians
```
Olympians.findAll
```

**Story 5**
```
Events.findAll(
  - Group by sportId
```

**Story 6**
This one will be a doozy.
```
OlympianEvents.findAll(
  - where: id: eventId
  - display all metalists
```