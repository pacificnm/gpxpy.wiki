## Core Tables

### Artist
```
- id
- name
- slug
```
### Album
```
- id
- title
- slug
- artist_id (FK to Artist)
```

#### Song
```
- id
- title
- slug
- album_id (FK to Album)
- track_number
- genre
- mp3_path
- gpx_path
- is_synced
- play_count
- created_at
- uploaded_by (FK to User)
```

## User-Related Tables

### FavoriteList
```
- id
- name
- user_id
- created_at
```

### FavoriteTrack
```
- id
- favorite_list_id (FK)
- song_id (FK)
```

### SetList
```
- id
- name
- user_id
- created_at
```

### SetListItem
```
- id
- setlist_id (FK)
- song_id (FK)
- order
```