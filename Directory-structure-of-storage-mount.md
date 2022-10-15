Currently I'm using this as the file layout for storage.  

```
storage
├── torrents
│  └── incoming
├── usenet
│  └── incoming
└── media
   ├── audiobooks 
   ├── kids-movies
   ├── kids-tv-shows
   ├── movies
   ├── sports
   └── tv-shows
```

* Sabnzb can only see '/stroage/usernet'.  
* Plex can only see '/storage/media'.  
* Radarr and Sonarr can see '/storage'.  [link to Docker Compose Files here]

This enables the ability to use hardlinks and instant moves. 