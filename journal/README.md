# Personal journal maintenance

This is a Jekyll journal for GitHub Pages. The existing website is untouched. Preview or deploy only after reviewing the parent site and Pages settings. This repository is public: do not commit private writing, photographs, exact itineraries or personal information unless you intend them to be public.

## Add entries

Use GitHub's Add file > Create new file, or ask ChatGPT to create an entry. Pages with YAML front matter will be automatically indexed. Photos can be added under journal/photos/; set cover and cover_alt on an entry, and use regular Markdown image syntax for inline photographs.

Travel: create journal/travel/destination.md with:

```yaml
---
layout: journal
title: Destination
section: travel
journal_kind: trip
trip_id: destination
period: YYYY-MM
permalink: /journal/travel/destination/
---
```

Restaurant: create journal/food/restaurant-name.md with:

```yaml
---
layout: journal
title: Restaurant name
section: food
journal_kind: restaurant
city: City
cuisine: Cuisine
trip: destination
rating: 8
permalink: /journal/food/restaurant-name/
---
```

Use a matching trip identifier to automatically show the restaurant in the trip chapter and a return link in the restaurant review. Omit trip and rating if not applicable.

Screen: create journal/screen/title.md with:

```yaml
---
layout: journal
title: Film or series name
section: screen
journal_kind: screen
format: Films
status: Watched
rating: 8
period: YYYY-MM
permalink: /journal/screen/title/
---
```

Use Films or Series; statuses can be Watchlist, Watching, or Watched. Add writing below the front matter if desired. Omit ratings when not rated.

Keep draft stories locally or in a private workspace until ready to share.