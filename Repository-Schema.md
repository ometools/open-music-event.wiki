## Repository Structure

- `<OrganizerName>/`
    
    - [`organizer-info.yaml`](#organization-model)
        
    - `<EventName>/`
        
        - [`event-info.yaml`](#musicevent-model)
            
        - `schedules/`
            
            - [`YYYY-MM-DD.yml`](#schedule-model)
                
        - `artists/`

            - [`ArtistName.md`](#artist-model)
                
---

## Organization Model

**File:** `organizer-info.yaml`  
Defines a single organizer’s metadata.

```yaml
# required: organization name
name: Wicked Woods

# optional: Images should be logos, with transparency, and in a square format
imageURL: https://example.com/logo.png 

address: 123 Forest Ave, City, Country
timeZone: America/Los_Angeles

siteMapImageURL: https://example.com/site-map.png

colorScheme:
  primaryColor: "#4A99EF"
  workshopsColor: "#FF6600"
```

---

## MusicEvent Model

**File:** `event-info.yaml`  
Describes one event under an organizer, including dates, location, and contact.

```yaml
# event-info.yaml

# required: event name
name: Wicked Woods 2024
address: 3901 Kootenay Hwy, Fairmont Hot Springs, BC V0B 1L1, Canada
timeZone: America/Denver
imageURL: https://.../main-image.png
siteMapImageURL: https://.../site-map.jpg

# optional. 
# If omitted, this will be determined by the first and last included schedules.
startDate: 2024-08-30
endDate: 2024-09-01

# optional.
# If omitted, default colors will be used.
colorScheme:
  primaryColor: "#4A99EF"
  workshopsColor: "#00CC88"

# optional
contactNumbers:
  # required: contact number
  - phoneNumber: 250-409-5887
    # required: contact label
    title: On Site Emergency Services
    description: Responds to on-site emergencies

  - phoneNumber: 250-000-1234
    title: Box Office

stages:
  - # required: stage name
    name: The Hallow
    # required: hex color
    color: 0x4A99EF
    imageURL: https://.../fractal-icon.png
  - 
  - name: The Unicorn Lounge
    color: 0xFF00FF
```

---

## Schedule Model

**File:** `schedules/2024-08-30.yml`  
Each YAML file defines one day’s schedule.
A day can start and end at any time, including going past midnight, but should be 24 hours or less.

```yaml
The Portal:
  - title: Opening Ceremony # A performance must have a title
    time: 4:30 PM


  - artist: Kerz # or at least one artist associated with it
    time: 5:30 PM

    # > [!NOTE] The name of the artist must match the name of the included artist file (case sensitive)
    # > A mismatch will not show this performance on the artists bio, and users will not be able to see artists details from the schedule.
  - title: "Overgrown Sunset" # optionally override the title for a set.
    artist: Overgrowth
    startTime: 6:30 PM
    endTime: 7:45 PM # A performance may have an explicit end time.

  - artist: Duskee
    time: 7:30 PM # If the endTime is omitted, this performance will end at the startTime of the next performance.

  - artists:
    - Ghillie
    - Skbr
    time: 8:30 PM

  - title: Sub Chakra Takeover
    artists:
        - Secret Headliner
        - Metafloor

    startTime: 9:30 PM
    endTime: 11:30 PM # The last performance of a schedule is required to have an endTime



# This is a simple, and striaghtforward schedule. Many schedules just need this information.
  Ursus:
  - artist: Woofax
    time: 3:00 PM

  - artist: Tube Screamer
    time: 4:30 PM

  - artist: Skreid
    time: 5:30 PM

  - title: Rabbit Hole Records Crew
    artists:
        - The Mad Hatter
        - Alice in Chainz
        - Queen of your Heart
    time: 6:30 PM

  - artist: Dragon Fli Empire
    time: 8:00 PM

  - artist: Def3
    time: 9:00 PM
```

---

## Artist Model

**File:** `artists/Boids.md`  
Markdown files with YAML front-matter for artist details.

```markdown
<!-- artists/Boids.md -->

---
imageURL: https://example.com/boids.png

links:

  - # required: link URL
    url: https://soundcloud.com/boids

    label: SoundCloud

  - # required: link URL
    url: https://instagram.com/boids
---

# Boids

An experimental electronic music project blending technology, nature, math, and art.
```