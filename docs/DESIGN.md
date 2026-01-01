## Design Decisions

### Why did you reference Songs in the Playlist instead of embedding them?

Songs are referenced instead of embedded to avoid duplication. A single song can belong to multiple playlists, and referencing ensures updates to a song are reflected everywhere. This design also prevents document size growth as playlists scale.

### Why did you reference the Artist in the Song model?

Referencing the artist allows fast queries such as fetching all songs by an artist without traversing albums. It improves read performance and avoids duplicating artist information across multiple song documents.
