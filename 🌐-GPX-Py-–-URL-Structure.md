## Authentication Routes
```
/accounts/register/         # Create account
/accounts/login/            # Login
/accounts/logout/           # Logout
/accounts/password_change/  # Change password
/accounts/password_reset/   # Reset password
```

## Navigation
```
/                           # Home (newest + most played)
/artists/                   # List all artists
/artist/<artist_slug>/                             
/artist/<artist_slug>/album/<album_slug>/
/artist/<artist_slug>/album/<album_slug>/song/<song_slug>/
```

## Uploads
```
/upload/mp3/                # Upload MP3
/upload/gpx/<song_id>/      # Upload GPX for a song
```

## Set Lists
```
/setlists/                       
/setlist/create/                 
/setlist/<setlist_id>/           
/setlist/<setlist_id>/play/      
/setlist/<setlist_id>/add/<song_id>/
```

## Favorites
```
/favorites/                         
/favorites/create/                 
/favorites/<favorite_list_id>/     
/favorites/<favorite_list_id>/add/<song_id>/
```
