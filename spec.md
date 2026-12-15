Rich Captions is a speculative format for closed-caption files that adds additional useful information to the caption file itself. The goal of Rich Caption (RC) files is (1) to empower caption users with more options to customise their closed-captioning experience, and (2) to represent relevant information about a video in a structured way.

*Key:*
- `*`: Mandatory. This property must have a valid value.
- `⬓`: This property contains information that may be shown in the caption itself, i.e., these are not customisation parameters or other metadata, but information that could appear on screen as a caption. 


## Block

The `Block` is the foundational base class from which all other elements in the format (such as `Speech` or `Music`) inherit. It defines the universal properties required for caption timing and basic property editing.

### Properties

| Property        | Type            | Description  |
| --------------- | --------------- | -------------|
|`type`|`Enum`| The kind of event (class) the block is captioning. Options are:  `Speech`, `Music`, `SoundEffect`, or `Misc`. |
| `timeStart`*    | `String`        | The precise timestamp when the block begins (e.g., `00:01:23.450`).       |
| `timeStop`*    | `String`        | The precise timestamp when the block ends (e.g., `00:01:28.000`).         |
| `notes`         | `String`        | Free-form text for author comments, context, or translator instructions.   |
| `tags`          | `Array<String>` | An array of descriptive markers for categorisation, conventionally prefixed with `#`.    |
|`associatedMarkedIntervalIDs` | `Array<String>` | An array of `markedIntervalID`(s) that the block is associated with.|
| `metadata`*      | `Object`        | A nested object containing system and attribution data for the block.      |


---

### Metadata Object (`metadata`)

The `metadata` object encapsulates tracking information. This data does not impact the content itself but is essential for version control, auditing, and collaborative editing.

| Property    | Type     | Description       |
| ----------- | -------- | ------------------|
| `blockID`*   | `String` | A universally unique identifier (e.g., UUID) for referencing the specific block. |
| `author`    | `String` | The identifier of the user, system, or program that created the block.           |
| `createdAt`* | `String` | An ISO 8601 timestamp indicating when the block was generated.                   |
| `updatedAt` | `String` | An ISO 8601 timestamp indicating when the block was last modified.               |

---

### Example (`Block`)

```json
{
  "type": "block",
  "timeStart": "00:01:23.450",
  "timeStop": "00:01:28.000",
  "notes": "Avoid the lower third; burned-in location text appears here.",
  "tags": ["#action-sync", "#needs-review"],
  "metadata": {
    "blockID": "550e8400-e29b-41d4-a716-446655440000",
    "author": "JaneDoe_Editor",
    "createdAt": "2026-07-16T11:00:00Z",
    "updatedAt": "2026-07-16T11:15:30Z"
  }
}
```

## Header

The `Header` is a global configuration object that sits at the beginning of every Rich Caption file. It defines file-wide mappings, supported languages, and dictionaries to ensure the block-level data remains lightweight and prevents repetitive declarations.


| Property             | Type     | Description |
| -------------------- | -------- | ------------|
| `speakers`           | `Object` | A dictionary mapping unique `speakerID` keys to their default `speaker` object values (names and descriptions). These default values will be used if a `speakerID` is used but no other details are given.                     |
| `presentLanguages` | `Object` | Key-value pairs of language codes *used* in the file to their human-readable names. If an ISO 639-1 code is available, please use this; otherwise custom codes are allowed (e.g., `{"pt-BR": "Brazilian Portuguese"}`, `{"SIM": "Simlish (a made-up language)"}`). |
| `supportedLanguages` | `Object` | Key-value pairs of language codes that viewers could select, i.e. languages that the file fully *supports*. If an ISO 639-1 code is available, please use this; otherwise custom codes are allowed (e.g., `{"pt-BR": "Brazilian Portuguese"}`, `{"SIM": "Simlish (a made-up language)"}`). |
|`fileMetadata`| `Object` | Collection of relevent meta-data about the rich caption file itself.|
`structuredTimeline`|`Object`| Used to indicate events that may extend beyond the duration of a single `Block`.

### File Metadata Object (`fileMetadata`)

| Property  | Type     | Description |
| ------ | -------- | --------|
|`aspectRatio` | `String` | The aspect ratio the caption file was composed for. E.g., `"16:9"` or `"4:5"`.|
|`associatedVideoFile`|`String`| The exact filename of the video used to generate the captions. E.g., `"Titanic_FinalEdit_Last_FINAL.mp4"`|
| `createdAt`* | `String` | An ISO 8601 timestamp indicating when the file was generated.                   |
| `updatedAt`* | `String` | An ISO 8601 timestamp indicating when the file was last modified.     |
| `createdBy`*    | `String` | The identifier of the user, system, or program that created the file.           |
| `lastEditedBy`*    | `String` | The identifier of the user, system, or program that last edited the file.           |


### Structured Timeline Object (`structuredTimeline`)
The `structuredTimeline` holds information that might extend beyond the duration of a single caption block.

| Property        | Type            | Description |
| --------------- | --------------- | --------------|
| `markerList` | `List<Object>` | A list of all `marker`(s) in the file, where a `marker` is an interval of time from the video that has a property to be annotated (e.g., scenes, chapters, longer pieces of music).|
| `positionDoNotCover` | `Array<Object>` | An array of spatial bounding boxes (defined in X/Y percentages) where captions/UI must _not_ be placed to avoid obscuring on-screen text or crucial visual elements, as well as start/stop times for when the identified area of the screen should _not_ be covered.|


#### Marker Object (`marker`)
| Property | Type    | Description  |
| -------- | ------- | -------------|
| `type`   | `Enum` | Identifies the reason that this time period is being marked. Options: `CHAPTER`, `SCENE`, `MUSIC_EVENT`, and `MISC`.  |
| `markerTimeStart`   | `String` | The precise timestamp when the marked interval begins (e.g., `00:01:23.450`).   |
| `markerTimeEnd`   | `String` | The precise timestamp when the marked interval ends (e.g., `00:02:25.950`).   |
| `markedIntervalID`   | `String` | A unique identifier for this marked interval. This allows multiple caption blocks to be associated with a longer event or occurence.|

::: note Basic Note
A marker with a null `markerTimeStart` and `markerTimeEnd` is valid and can serve as a flexible mechanism to group relevant blocks.
:::

---

#### Example (`structuredTimeline`)

```json

"structuredTimeline": { 
  "markerList": [
    "marker": {
      "type": "MUSIC_EVENT",
      "markerTimeStart": "00:01:23.450",
      "markerTimeEnd": "00:03:23.450",
      "markedIntervalID": "OpeningSong"
    },
  ],
  "positionDoNotCover": [
    {
      "xMin": 0.05,
      "xMax": 0.42,
      "yMin": 0.78,
      "yMax": 0.92,
      "doNotCoverTimeStart": "00:03:23.450",
      "doNotCoverTimeEnd": "00:05:04.600"
    },
    {
      "xMin": 0.82,
      "xMax": 0.96,
      "yMin": 0.04,
      "yMax": 0.12,
      "doNotCoverTimeStart": "00:00:00.000",
      "doNotCoverTimeEnd": "01:53:43.900"
    }
  ]
}
```

#### Position Do Not Cover Object (`positionDoNotCover`)

Each object in the `positionDoNotCover` array defines a bounding box (restricted rectangular area) on the screen using 0.0-1.0 normalised coordinates (X,Y). `0.0,0.0` represents the top-left corner, `0.5,0.5` represents the middle of the screen, and `1.0,1.0` represents the bottom-right corner. An increase in X represents moving to the right of the screen, and an increase in Y represents moving towards the bottom of the screen.

| Property | Type    | Description  |
| -------- | ------- | ------|
| `xMin`   | `Float` | The left-most edge of the restricted area as a percentage of screen width (0.0-1.0).    |
| `xMax`   | `Float` | The right-most edge of the restricted area as a percentage of screen width (0.0-1.0).   |
| `yMin`   | `Float` | The top-most edge of the restricted area as a percentage of screen height (0.0-1.0).    |
| `yMax`   | `Float` | The bottom-most edge of the restricted area as a percentage of screen height (0.0-1.0). |
| `doNotCoverTimeStart`   | `String` | The precise timestamp from which the indicated area of the screen should not be covered (e.g., `00:01:23.450`).   |
| `doNotCoverTimeEnd`   | `String` | The precise timestamp when the protection for the indicated area of the screen ends (e.g., `00:02:25.950`).  |

---

### Example (`Header`)

```json
{
  "type": "Header",
  "speakers": {
    "104": {
      "speakerID": "104",
      "narrativeName": "John",
      "descriptiveName": "Man in Suit",
      "spoilerName": "Dad"
    },
    "107_A": {
      "speakerID": "107_A",
      "narrativeName": "Sarah",
      "descriptiveName": "Doctor",
      "spoilerName": "Sister"
    }
  },
  "presentLanguages": {
    "en": "English",
    "es": "Spanish"
  },
  "supportedLanguages": {
    "en": "English",
    "pt-BR": "Brazilian Portuguese"
  },
  "fileMetadata[PR1.1]": {
    "aspectRatio": "16:9",
    "associatedVideoFile": "MyMovie.mp4"
  }
}

```

## Common Properties

Several properties are shared across `Speech`, `Music`, and `Sound Effects` blocks (but not by `Misc` blocks). 

| Property         | Type      | Description  |
| ---------------- | --------- | -------------|
|`source` |`Object` | The origin or cause of a sound or communication event.|
|`sonicDescription`|`Object` | The sonic characteristics of the sound, including relative loudness and frequency information. |
| `importance`     | `Enum`        | The extent to which omitting the sound could affect a viewer's interpretation or understanding of the audiovisual content. It does not necessarily correspond to the loudness or prominence of the sound. Options are: `NOT_AT_ALL_IMPORTANT`, `SOMEWHAT_IMPORTANT`, `MODERATELY_IMPORTANT`, `VERY_IMPORTANT` and `EXTREMELY_IMPORTANT`. |


#### Source Object (`source`)

| Property         | Type      | Description   |
| ---------------- | --------- | --------|
| `isDiegetic`     | `Boolean` | Where the communication originates from. `true` if the source exists within the world of the video (e.g., a radio playing in a scene); `false` if external (e.g., a narrator). |
| `visualPresence` | `Enum`    | How clearly visible the sound source or person communicating is in the video while they are communicating. Options: `"FOCUS"`, `"CLEARLY_IN_FRAME"`, `"PARTIALLY_IN_FRAME"` (partially obscured or only briefly in the shot), `"FULLY_HIDDEN_IN_FRAME"` (cannot be seen but it is known they are "in" frame e.g., behind a closed door), `"NOT_IN_FRAME"`.  |
| `locationDescription`⬓       | `String`  | Free-text description of the location of the source (e.g., `"Behind the door"`, `"Over the PA system"`, `"Circling"`). |
| `location` | `Array<Float>`| A pair of X/Y coordinates (as 0.0-1.0 percentages) to identify the location of the sound source on screen. (e.g., `[0.8, 0.2]`) |
| `movement`  | `Object` | Spatial movement of the sound, specifying its starting and ending coordinates. |

##### Movement Object (`movement`)

| Property | Type   | Description    |
| -------- | ------ | ---------|
| `from`   | `Array<Float>` | Starting location of the sound, using the X/Y values defined for `location`. |
| `to`     | `Array<Float>` | Ending location of the sound, using the X/Y values defined for `location`. |
|`keyFrames` |`Object`| Key-value pairs for key frames. The key is the absolute video time and the value is the location, using the X/Y values defined for `location`. E.g., `{"00:23:05.675": [0.8, 0.3], "00:23:06.100": [0.9, 0.2]}.`|

::: note Basic Note
If `keyFrames` is null, it will be assumed that the source moves at a constant linear speed along a straight line between `from` and `to`.
:::

#### Example (`source`)

```json
"source": {
  "isDiegetic": true,
  "visualPresence": "CLEARLY_IN_FRAME",
  "locationDescription": "Drone circling overhead",
  "movement": {
    "from": [0.15, 0.25],
    "to": [0.85, 0.20],
    "keyFrames": {
      "00:01:12.500": [0.15, 0.25],
      "00:01:13.250": [0.60, 0.30],
      "00:01:14.000": [0.85, 0.20]
    }
  }
},

"source": {
  "isDiegetic": true,
  "visualPresence": "PARTIALLY_IN_FRAME",
  "locationDescription": "Car passing across the background",
  "location": [0.0, 0.65]
}
```


#### Sonic Description Object (`sonicDescription`)

`sonicDescription` describes the sonic properties of the sound/communication event. These properties concern how the event sounds within the scene rather than its stylistic or genre identity.

| Property      | Type     | Description  |
| ------------- | -------- | ---------|
| `description`⬓ | `String` | Free-text description of relevant sonic qualities, such as `"muffled"`, `"distorted"`, or `"tinny"`. |
| `relativeLoudness`    | `Enum`   | The loudness of the music relative to other sounds in the scene. Options: `"EXTREMELY_QUIET"`, `"VERY_QUIET"`, `"QUIET"`, `"MEDIUM"`, `"LOUD"`, `"VERY_LOUD"`. Taken from (Sridhar, 2026).             |
| `frequencyRangeEnergies`   | `Object` | Key-value pairs of the approximate average energy of the music in the 10 standard audiometric bands. NOTE: This is something very likely to be done by a computer. Keys are the frequencies in Hz with a "k" indicating thousand (125, 250, 500, 1k, 2k, 3k, 4k, 6k, 8k, 10k) and the values are classes of energey ("low", "medium-low", "medium", "medium-high", "high") E.g., (`"125"` : `"high"`, `"250"` : `"medium-high"`, etc.) From (Sridhar, 2026).

##### Example (`sonicDescription`)
```json
"sonicDescription": {
  "description": "slightly muffled",
  "relativeLoudness": "QUIET",
  "frequencyRangeEnergies": {
    "125": "high",
    "250": "medium-high",
    "500": "medium",
    "1k": "medium-low",
    "2k": "low",
    "3k": "low",
    "4k": "low",
    "6k": "low",
    "8k": "low",
    "10k": "low"
  }
}
```

## Speech

_Inherits from:_ [`Block`](#block)

The `Speech` class represents ways of communicating that have well-established lexical meaning. This includes spoken languages, signed languages, and fictitious/constructed languages. `Speech` operates at a block-level, which represents a single chunk or unit of speech/signing to be communicated, and a segment-level, in which particular words or phrases in the Speech block can be given distinct customisation parameters.

These properties apply to the entire speech event.

| Property    | Type    | Description  |
| -------------| ------| -----|
| `speaker`        | `Object`         | Identifying information about the entity communicating.        |
| `lexicalContent` | `Object`         | The verbatim communication (i.e. what was said or signed) or its translations.  |
| `speechDetails`    | `Object`         | Block-level values for manner of speech and sonic properties. These apply to all segments unless overridden at the segment level. |
| `segments`       | `Array<Segment>` | An ordered list of `Segment` objects breaking the block down into smaller timed units (e.g., words, phrases, syllables). |
| [`source`](#source-object-source) |`Object` | The origin or cause of a sound or communication event. |
|`sonicDescription`|`Object` | The sonic characteristics of the communication, including relative loudness and frequency information. The common `sonicDescription` property. |
| `importance`     | `Enum`        | The extent to which omitting the sound could affect a viewer's interpretation or understanding of the audiovisual content. It does not necessarily correspond to the loudness or prominence of the sound. Options are: `NOT_AT_ALL_IMPORTANT`, `SOMEWHAT_IMPORTANT`, `MODERATELY_IMPORTANT`, `VERY_IMPORTANT` and `EXTREMELY_IMPORTANT`. |

---

### Speech Event Objects

#### Speaker Object (`speaker`)

Default `speaker` properties are defined in the `Header`. If there are any differences between the `Header` speaker object and the `speech`-level speaker object, the `speech`-level object will take priority. 

| Property          | Type      | Description  |
| ----------------- | --------- | ----------|
| `speakerID`       | `String` | A unique value used to identify a speaker in the project. This ID could be shared across videos (e.g., across episodes of a show).|
| `narrativeName`⬓   | `String`  | The name the character is known by in the narrative (e.g., `"Sarah"`, `"Prof. X"`). NOTE: Some characters speak before their names are revealed. In this case, it is recommended to input an empty string value of `""` in the narrativeName until the audience knows their name, indicating that systems should use other names until the narrative name is appropriate.|
| `descriptiveName`⬓ | `String`  | A physical or contextual description (e.g., `"Man in red hat"`). NOTE: Some contextual descriptors like `"Mom"` or `"CEO"` should only be used if this description is already clearly established.|
| `spoilerName`⬓     | `String`  | The name to be displayed if character identity `"spoilers"` are desired. For example, if a character's identity is masked or hidden, say as `Superhero X`, but later revealed to be a named character, say `Jane Doe`, then the `spoilerName` for both `Superhero X` and `Jane Doe` would be `Jane Doe`. |


::: note Basic Note
Sometimes characters change or evolve over the course of a video. It is up to the captioner to determine if this change is significant enough for them to be a new "character". 
For example, are "Batman" and "Bruce Wayne" different characters? What about "Young Forrest Gump" and "Forrest Gump" (when he is an adult)? 
We recommend using “versioned” speakerIDs for related speakers (e.g.,  Forrest Gump might be “1_adult”, and Forrest as a child might be “1_young”).
:::


#### Lexical Content Object (`lexicalContent`)

| Property       | Type      | Description  |
| -------------- | --------- | ------------|
| `original`⬓     | `Object`  | The verbatim communication in its primary language, keyed by ISO code (e.g., `{"es": "..."}`).                            |
| `translations`⬓ | `Object`  | Key-value pairs of ISO language codes to translated strings (e.g., `{"en": "...", "pt": "...", "en-simplified": "..."}`). |
| `isBurnedIn`   | `Boolean` | `true` if this specific block is already burned into the source video file as open captions; `false` otherwise. |

#### Speech Details Object (`speechDetails`)

::: note Basic Note
This object can exist at both the block level (as a default) and the Segment level (as an override).
:::

| Property           | Type     | Description |
| ------------------ | -------- | ------------|
| `language`⬓         | `String` | **(Segment-level only)** ISO language code overriding the block's primary language. Used for code-switching (mixed languages).                      |
| `mannerOfSpeech`⬓   | `String` | The affect or style of communication (e.g., `"Sarcastic"`, `"Happy"`).                                                                              |
| `accentGeneral`⬓    | `String` | Description of an accent in general terms, such as a country, large region, or cultural group (e.g., `"Thick Australian accent"`, `"Deaf accent"`). |
| `accentSpecific`⬓   | `String` | Description of a highly specific accent, such as a region within a nation (e.g., `"Thick Texan accent"`).                                           |
| `impersonation`⬓    | `String` | Descriptive string if the speaker is mimicking another entity (e.g., `"As Dolly Parton"`).                                                          |
| `sonicQualities`⬓ | `String` | Environmental effects altering the sound (e.g., `"Muffled"`, `"Distorted"`).                                                                        |
| `vocalDelivery`⬓      | `Enum`   | The volume at which speech in particular is delivered. Options: `"WHISPER"`, `"NORMAL"`, `"SHOUT"`. |
|`intelligibility` |`Enum` | How intelligible, or easily recognised, the communication is. This is different from how loud someone is speaking, or if what they are saying makes sense. E.g., if someone is mumbling this would have low intelligibility, but if someone is clearly saying nonsensical words like "Red, band, go!", even if it is difficult to understand the "meaning" of what they are saying, if the words/signs are easily recognised then it would be intelligible. Possible values: `NOT_AT_ALL`, `SOMEWHAT`, `MODERATELY`, `VERY`, and `EXTREMELY`.  |

---

### Segment-Level Properties (`Segment`)

Segments are the lowest configurable units within a `Speech` block. Timing is optional at the segment level; if omitted, rendering engines should interpolate based on the parent block's start and stop times.

| Property      | Type     | Description  |
| ------------- | -------- | ----------|
| `content`⬓     | `String` | The specific unit of communication (e.g., a word, syllable, or punctuation mark).     |
| `timeStart`   | `String` | The start timestamp of this specific segment.   |
| `timeStop`    | `String` | The end timestamp of this specific segment.     |
| `speechDetails` | `Object` | Segment-specific overrides, such as language shifts or vocal delivery. |

---

### Example Speech (`Segment`)

This example demonstrates a primarily English sentence with a Spanish phrase embedded within it, utilising segment-level language overrides to communicate that the phrase "chico genial" is a Spanish phrase in an English sentence.

```json
{
  "type": "Speech",
  "timeStart": "00:01:10.000",
  "timeStop": "00:01:12.500",
  "importance": "VERY_IMPORTANT",
  "speaker": {
    "speakerID": "104",
    "narrativeName": "John",
    "descriptiveName": "Man in Suit",
    "spoilerName": "Dad"
  },
  "source": {
    "isDiegetic": true,
    "visualPresence": "FOCUS",
    "locationDescription": "Centre stage",
    "location": [0.4,0.7]
  },
  "lexicalContent": {
    "original": {
      "en": "Look at this chico genial over here."
    },
    "translations": {
      "es": "Mira a este chico genial por aquí."
    },
    "isBurnedIn": false
  },
  "speechDetails": {
    "mannerOfSpeech": "Casual",
    "vocalDelivery": "NORMAL"
  },
  "segments": [
    {
      "content": "Look at this ",
      "timeStart": "00:01:10.000"
    },
    {
      "content": "chico genial ",
      "timeStart": "00:01:11.200",
      "speechDetails": {
        "language": "es",
        "mannerOfSpeech": "Enthusiastic"
      }
    },
    {
      "content": "over here.",
      "timeStart": "00:01:12.000"
    }
  ],
  "metadata": {
    "blockID": "550e8400-e29b-41d4-a716-446655440001",
    "author": "JaneDoe_Editor",
    "createdAt": "2026-07-01T14:30:00Z",
    "updatedAt": "2026-07-01T15:10:00Z"
  }
}
```

## Music

_Inherits from:_ [`Block`](#block)

The `Music` class represents a time-bounded musical event. A Music block may describe an entire musical work, an excerpt from a work, incidental music, a recurring motif, or another musical event with a defined start and stop.

Music descriptions may contain both structured information about the music itself and authored natural-language descriptions. Structured information allows rendering systems to adapt captions according to user preferences and available display space, while authored text provides a lightweight fallback and allows captioners to preserve descriptions that cannot easily be decomposed.

| Property            | Type             | Description |
| ------------------- | ------------------------ | -----|
| `musicMetadata`     | `Object`                 | Information identifying the specific musical work or recording, where known.   |
| `musicalAttributes` | `Object`                 | Structured musical characteristics such as tempo, key, and genre.          |
| `musicalFunction`   | `Array<String>`          | One or more functions the music serves within the audiovisual material.       |
| `lyrics`            | `Object`                 | Lyrics occurring during this musical event, where applicable. |
| `displayText`⬓      | `String`                 | Optional authored natural-language description of the musical event. May be used directly by renderers or as a fallback when richer structure is unavailable (e.g., the sentence `"Energetic drums bang on while a deep, synth bass quakes"` might be provided as a fallback to a structured representation of the two instruments). |
| `descriptionUnits`  | `Array<DescriptionUnit>` | Structured descriptions of individual musically relevant objects or layers, such as instruments, rhythms, motifs, or voices.  |
| `segments`          | `Array<MusicSegment>`    | Optional timed subdivisions of the musical event. Segment-level values override corresponding block-level values. When a segment supplies a nested object, only the properties explicitly supplied by the segment override the corresponding block-level properties. Other properties continue to inherit from the parent block. For example, a block may define `"QUIET"` as its `relativeLoudness`, while a segment may override this with `"LOUD"`. The override applies only to that segment; other properties continue to inherit from the parent block. |
| `source`            | `Object`                 | The common `source` object. Spatial and diegetic information about where the music originates.   |
| `importance`     | `Enum`        | The common `importance` property. Describes the importance of the music to experiencing/understanding the video.  |
| `sonicDescription`  | `Object`   | The common `sonicDescription` property.  The sonic characteristics of the music.|

---

### Music Metadata Object (`musicMetadata`)

`musicMetadata` identifies the musical work or recording when this information is known.

Common metadata is represented through explicitly defined properties. Less common metadata may be included using `additionalMetadata`, allowing the format to remain extensible without requiring a predefined field for every possible music-industry metadata standard.

| Property             | Type            | Description                                                                                      |
| -------------------- | --------------- | ------------------------------------------------------------------------------------------------ |
| `title`⬓              | `String`        | Title of the musical work or recording.                                                          |
| `artist`⬓             | `String`        | Primary credited artist or performer.                                                            |
| `year`               | `Integer`       | Year of release, where known.                                                                    |
| `album`              | `String`        | Album or collection containing the recording.                                                    |
| `composer`           | `Array<String>` | Composer or composers of the musical work.                                                       |
| `lyricist`           | `Array<String>` | Lyricist or lyricists.                                                                           |
| `copyrightOwner`     | `Array<String>` | Copyright owner or owners, where relevant and known.                                             |
| `identifiers`        | `Object`        | Known external identifiers, expressed as key-value pairs using the identifier scheme as the key. |
| `additionalMetadata` | `Object`        | Additional metadata not represented by the predefined properties.                                |

#### Example (`musicMetadata`)

```json
"musicMetadata": {
  "title": "The Batman Theme",
  "artist": "Danny Elfman",
  "year": 1989,
  "album": "Batman (Original Motion Picture Score)",
  "composer": ["Danny Elfman"],
  "lyricist": [],
  "identifiers": {
    "ISWC": "T-070.232.924-5",
    "ISRC": "USWB10000074"
  }
}
```

---

### Musical Attributes Object (`musicalAttributes`)

`musicalAttributes` contains structured characteristics of the music itself. These describe the musical event as a whole rather than individual description units.

| Property | Type            | Description                                                                                      |
| -------- | --------------- | ------------------------------------------------------------------------------------------------ |
| `bpm`    | `Float`         | Approximate tempo in beats per minute.                                                           |
| `key`    | `String`        | Musical key, where identifiable and relevant.                                                    |
| `genre`⬓  | `Array<String>` | One or more genres or musical styles associated with the event (e.g., `["synth-pop", "dance"]`). |

---

### Function (`musicalFunction`)

`musicalFunction` describes what the music appears to contribute to the audiovisual material. It is distinct from `importance`: a function describes the role of the music, whereas `importance` concerns the priority of captioning the event.

Zero or more functions may be specified.

Current values are:

- `SET_MOOD_TONE`
- `CONVEY_PRESENCE_ABSENCE_PLACE_TIME`
- `CONNECT_TO_CULTURAL_TOPICS`

Further functions may be added.

#### Example (`musicalFunction`)

```json
"musicalFunction": [
  "SET_MOOD_TONE",
  "CONVEY_PRESENCE_ABSENCE_PLACE_TIME"
]
```

---

### Lyrics Object (`lyrics`)

`lyrics` contains sung or otherwise musically performed lexical content occurring within the Music block.

| Property       | Type      | Description                                                             |
| -------------- | --------- | ----------------------------------------------------------------------- |
| `original`⬓     | `Object`  | Lyrics in their original language, keyed by ISO language code.          |
| `translations`⬓ | `Object`  | Optional translations, keyed by ISO language code.                      |
| `isBurnedIn`   | `Boolean` | `true` if the lyrics are already displayed as part of the source video. |

#### Example (`lyrics`)

```json
"lyrics": {
  "original": {
    "en": "There's a starman waiting in the sky"
  },
  "translations": {
    "pt-BR": "Sempre estar lá, e ver ele voltar"
  },
  "isBurnedIn": false
}
```

---

### Description Units (`descriptionUnits`)

`descriptionUnits` provide structured descriptions of identifiable musical objects or layers.

A unit is organised around an `anchor`: the primary musical element being described, such as an instrument, voice, rhythm, or the music as a whole. Descriptors are then associated with that anchor.

This structure allows information about different musical elements to remain semantically associated. For example, in:

> _energetic banjo plays with a slow, quiet bongo grooving warily_

`energetic` and `plays` may be associated with the banjo, while `slow`, `quiet`, `grooving`, and `warily` may be associated with the bongo.

For the moment, description units do **not** have independent importance values. Renderers may select or transform structured information according to user preferences and available space, but the specification does not require captioners to assign a relative priority to every musical object or descriptor.

::: note Basic Note
`displayText` preserves an authored surface rendering. `descriptionUnits` encode semantic information and are not required to reproduce `displayText` verbatim; renderers may introduce, remove, or reorder grammatical material when constructing captions from structured data.
:::

::: note Basic Note
Descriptors associated with an anchor do not override corresponding block-level structured properties. For example, describing an instrument as `"quiet"` does not change the event-level `relativeLoudness`.
:::

#### Description Unit Object

| Property      | Type            | Description                                        |
| ------------- | --------------- | -------------------------------------------------- |
| `anchor`      | `Object`        | The primary musical element described by the unit. |
| `descriptors` | `Array<Object>` | Structured descriptors associated with the anchor. |
| `displayText`⬓ | `String`        | Optional authored rendering of the complete unit.  |

#### Anchor Object

| Property | Type     | Description                                                                                              |
| -------- | -------- | -------------------------------------------------------------------------------------------------------- |
| `type`   | `String` | Semantic category of the anchor, such as `"instrument"`, `"voice"`, `"rhythm"`, `"motif"`, or `"music"`. |
| `value`⬓  | `String` | Human-readable identification of the anchor, such as `"banjo"`, `"bongo"`, or `"Woody's theme"`.         |

#### Descriptor Object

| Property | Type     | Description                                                                                            |
| -------- | -------- | ------------------------------------------------------------------------------------------------------ |
| `type`   | `String` | Semantic role of the descriptor, such as `"quality"`, `"action"`, `"manner"`, or `"affectiveQuality"`. |
| `value`⬓  | `String` | Descriptive value associated with the anchor.                                                          |

The descriptor vocabulary is intentionally extensible. Renderers should not assume that the order in which descriptors are listed reflects either their relative importance or their surface order in a particular language. This is especially relevant in multilingual contexts, as word order may change when `descriptionUnits` are translated. For example, the English phrase `"a distant metallic sound"` may be rendered in Portuguese as `"um som metálico distante"`.

#### Example (`descriptionUnits`)

```json
"descriptionUnits": [
  {
    "anchor": {
      "type": "instrument",
      "value": "banjo"
    },
    "descriptors": [
      {
        "type": "quality",
        "value": "energetic"
      },
      {
        "type": "action",
        "value": "plays"
      }
    ],
    "displayText": "energetic banjo plays"
  },
  {
    "anchor": {
      "type": "instrument",
      "value": "bongo"
    },
    "descriptors": [
      {
        "type": "quality",
        "value": "slow"
      },
      {
        "type": "quality",
        "value": "quiet"
      },
      {
        "type": "action",
        "value": "grooving"
      },
      {
        "type": "manner",
        "value": "warily"
      }
    ],
    "displayText": "a slow, quiet bongo grooving warily"
  }
]
```

The corresponding block-level `displayText` might be:

```json
"displayText": "energetic banjo plays with a slow, quiet bongo grooving warily"
```

A lightweight authoring workflow may provide only `displayText`. More detailed authoring workflows may additionally provide `descriptionUnits`, allowing renderers to adapt the description semantically.

---

### Segment-Level Properties (`segments`)

Music segments are optional timed subdivisions of a Music block. They are useful where characteristics change within a single musical event without requiring the entire event to be represented as a new block.

Timing is optional. Where omitted, rendering systems may infer timing from the parent block or neighbouring segments. If `timeStart` is provided with no corresponding `timeStop`, the parent block's `timeStop` is presumed.

| Property           | Type                     | Description                                                         |
| ------------------ | ------------------------ | ------------------------------------------------------------------- |
| `timeStart`        | `String`                 | Start timestamp of the segment.                                     |
| `timeStop`         | `String`                 | End timestamp of the segment.                                       |
| `musicalFunction`         | `Array<String>`          | Segment-specific function values overriding the block-level value.  |
| `sonicDescription` | `Object`                 | Segment-specific sonic properties overriding the block-level value. |
| `lyrics`           | `Object`                 | Lyrics occurring specifically during this segment.                  |
| `displayText`⬓      | `String`                 | Optional authored description specific to the segment.              |
| `descriptionUnits` | `Array<DescriptionUnit>` | Optional structured descriptions specific to the segment.           |

::: note Basic Note
Properties omitted from a segment inherit their values from the parent Music block.
:::


### Full Example (`Music`)

```json
{
  "type": "Music",
  "timeStart": "00:01:12.000",
  "timeStop": "00:01:18.500",

  "importance": "VERY_IMPORTANT",

  "source": {
    "isDiegetic": true,
    "visualPresence": "NOT_IN_FRAME",
    "locationDescription": "Radio behind the kitchen door"
  },

  "musicMetadata": {
    "title": "Example Song",
    "artist": "Example Artist",
    "year": 1984
  },

  "musicalAttributes": {
    "bpm": 128,
    "key": "A minor",
    "genre": ["synth-pop", "dance"]
  },

  "musicalFunction": ["SET_MOOD_TONE", "CONVEY_PRESENCE_ABSENCE_PLACE_TIME"],
  "sonicDescription": {
    "description": "slightly muffled",
    "relativeLoudness": "QUIET",
    "frequencyRangeEnergies": {
      "125": "low",
      "250": "low",
      "500": "low",
      "1k": "medium-low",
      "2k": "medium",
      "3k": "medium-high",
      "4k": "high",
      "6k": "high",
      "8k": "high",
      "10k": "medium-high"
    }
  },


  "displayText": "energetic banjo plays with a slow, quiet bongo grooving warily",

  "descriptionUnits": [
    {
      "anchor": {
        "type": "instrument",
        "value": "banjo"
      },
      "descriptors": [
        {
          "type": "quality",
          "value": "energetic"
        },
        {
          "type": "action",
          "value": "plays"
        }
      ],
      "displayText": "energetic banjo plays"
    },
    {
      "anchor": {
        "type": "instrument",
        "value": "bongo"
      },
      "descriptors": [
        {
          "type": "quality",
          "value": "slow"
        },
        {
          "type": "quality",
          "value": "quiet"
        },
        {
          "type": "action",
          "value": "grooving"
        },
        {
          "type": "manner",
          "value": "warily"
        }
      ],
      "displayText": "a slow, quiet bongo grooving warily"
    }
  ],

  "lyrics": {
    "original": {
      "en": "Example lyric line"
    },
    "isBurnedIn": false
  },

  "segments": [
    {
      "timeStart": "00:01:16.000",
      "sonicDescription": {
        "relativeLoudness": "LOUD"
      }
    }
  ],

  "notes": "Music is initially faint but establishes activity occurring off-screen.",

  "tags": ["#party", "#recurring-theme"],

  "metadata": {
    "blockID": "550e8400-e29b-41d4-a716-446655440002",
    "author": "JaneDoe_Editor",
    "createdAt": "2026-07-01T14:30:00Z",
    "updatedAt": "2026-07-01T15:10:00Z"
  }
}
```

## Sound Effects

**Inherits from:** [`Block`](#block)

The `SoundEffect` class represents a time-bounded non-lexical, non-musical sound event. A SoundEffect block may describe an individual sound, a sequence of related sounds, a continuous environmental sound, or another sound event with a defined start and stop.

Sound effect descriptions may contain both structured information about the sound itself and authored natural-language descriptions. Structured information allows rendering systems to adapt captions according to user preferences and available display space, while authored text provides a lightweight fallback and allows captioners to preserve descriptions that cannot easily be decomposed.

| Property     | Type       | Description  |
| ------------------ | --------------| ----|
| `soundRecognisedDetails`    | `Object`                    | Information identifying a specific or culturally recognisable sound, or information about its production, where known.                                       |
| `function`         | `Array<String>`             | One or more functions the sound serves within the audiovisual material. |
| `displayText`⬓      | `String`                    | Optional authored natural-language description of the sound effect. May be used directly by renderers or as a fallback when richer structure is unavailable. |
| `descriptionUnits` | `Array<DescriptionUnit>`    | Structured descriptions of individual sounds, sound sources, actions, or other relevant elements within the event.                                           |
| `segments`         | `Array<SoundEffectSegment>` | Timed subdivisions of the sound effect event. Segment-level values override corresponding block-level values.     |
|`associatedSpeakerID` | `String` | `speakerID` of the character that made the sound, if relevant. E.g., if Sarah laughed, associating Sarah's `speakerID` with the specific laugh. |
| `source`           | `Object`     | Spatial and diegetic information about where the sound originates. Uses the same common `source` object.|
| `importance`     | `Enum`        | The common `importance` property.  |
| `sonicDescription` | `Object`   | Sonic characteristics of the sound effect. The common `sonicDescription` property.|

---

### Sound Recognised Details Object (`soundRecognisedDetails`)

`soundRecognisedDetails` identifies a specific or culturally recognisable sound, or provides information about the production of the sound, where this information is known. This is more likely to be generated/tagged by a computer.

| Property   | Type   | Description|
| ----------- | --------- | -----|
| `name`               | `String`  | Name or recognised identity of the sound, where known.     |
| `category`           | `String`  | General category of sound.    |
| `year`               | `Integer` | Year associated with the original recording or creation of the sound, where known.     |
| `sourceName`             | `String`  | The name of the original work, collection, recording, or other source from which the sound originates. |
| `performer`          | `String`  | Performer responsible for the sound, where applicable.                                 |
| `recordingTechnique` | `String`  | Information about how the sound was recorded or produced, where relevant.              |
| `identifiers`        | `Object`  | External or domain-specific identifiers, where available. Most relevant to those using sound effect libraries, etc. |
| `additionalMetadata` | `Object`  | Additional metadata not represented by the predefined properties.  |


#### Example (`soundRecognisedDetails`)

```json
"soundRecognisedDetails": {
  "name": "Wilhelm scream",
  "category": "Human vocalisation",
  "year": 1951,
  "sourceName": "Distant Drums",
  "performer": "Sheb Wooley (attributed)",
  "recordingTechnique": "Studio-recorded sound effect",
  "identifiers": {
    "assetID": "SFX-HUM-SCREAM-001",
    "libraryID": "WB-SFX-0427"
  },
  "additionalMetadata": {
    "originalScene": "Recorded for a scene in which a man is attacked by an alligator",
    "laterAssociation": "Named after Private Wilhelm in The Charge at Feather River (1953)",
    "library": "Warner Bros. sound effects library"
  }
}
```

---

### Function (`function`)

`function` describes what a sound effect contributes to the audiovisual material. It is distinct from `importance`: function describes the role of the sound, whereas importance concerns the priority of captioning the event.

Zero or more functions may be specified. A sound effect may serve multiple functions simultaneously.

The following values are shared with Music:

- `SET_MOOD_TONE`
- `CONVEY_PRESENCE_ABSENCE_PLACE_TIME`
- `CONNECT_TO_CULTURAL_TOPICS`

The following additional values are proposed for Sound Effects:

- `CONVEY_ACTION_EVENT` — Communicates an action or event, including those occurring outside the visible scene.
- `REVEAL_NARRATIVE_INFORMATION` — Provides information that contributes to the viewer's understanding of the narrative, such as revealing an unseen presence, danger or significant development.
- `SIGNAL_TRANSITION_CHANGE` — Indicates a change in state, activity or situation, such as an engine stopping, a door opening or an alarm activating.

#### Example

A quiet metallic click might indicate a door being unlocked, revealing that someone has gained access to a locked room.

```json
"function": [
  "CONVEY_ACTION_EVENT",
  "REVEAL_NARRATIVE_INFORMATION"
]
```

Although the sound may be quiet, it could have high `importance` because it communicates a significant narrative development.


---

### Description Units (`descriptionUnits`)

`descriptionUnits` provide structured descriptions of individual sounds, sound sources, actions, or other identifiable elements within a sound effect event.

Each unit is organised around an `anchor`: the primary element being described. Descriptors are associated with that anchor to describe its actions, qualities, or manner.

This structure allows information about different elements of a sound effect to remain semantically associated, while supporting different approaches to describing the same auditory event.

#### Sound-Centred and Source-Centred Descriptions

Description units support two complementary approaches to describing sound effects:

- **Sound-centred descriptions** focus on the audible event itself, such as footsteps, a crash, or a ringing sound.
- **Source-centred descriptions** focus on the entity or action producing the sound, such as a person walking, a glass breaking, or a telephone ringing.

Captioners may use either approach or combine both within the same sound effect event. Where both perspectives are represented in the structured data, rendering systems may select or combine information according to listener preferences and available display space.

For example, the same event might be described as:

- **Sound-centred:** "Click"
- **Source-centred:** "Camera turns off"
- **Combined:** "Camera turns off with a soft click"

Neither approach is considered inherently preferable. The appropriate level and focus of description depend on the audiovisual context and the information available to the captioner.

As with Music, description units do not currently have independent importance values. Renderers may select or transform structured information according to user preferences and available space, but captioners are not required to assign a relative priority to every element or descriptor.

`displayText` preserves an authored natural-language rendering, while `descriptionUnits` encode semantic information. Renderers are not required to reproduce the authored text verbatim and may introduce, remove, or reorder grammatical material when constructing captions.

Descriptors associated with an individual anchor do not override corresponding block-level structured properties. For example, describing footsteps as `"quiet"` does not change the event-level `relativeLoudness`.

#### Description Unit Object

| Property      | Type            | Description                                                                      |
| ------------- | --------------- | -------------------------------------------------------------------------------- |
| `anchor`      | `Object`        | The primary sound, source, action, or other event element described by the unit. |
| `descriptors` | `Array<Object>` | Structured descriptors associated with the anchor.                               |
| `displayText`⬓ | `String`        | Optional authored rendering of the complete unit.                                |

#### Anchor Object

| Property | Type     | Description                                                                                                 |
| -------- | -------- | ----------------------------------------------------------------------------------------------------------- |
| `type`   | `String` | Semantic category of the anchor, such as `"sound"`, `"object"`, `"person"`, `"animal"`, or `"environment"`. |
| `value`⬓  | `String` | Human-readable identification of the anchor, such as `"footsteps"`, `"person"`, `"keys"`, or `"thunder"`.   |

The anchor vocabulary is intentionally extensible, allowing captioners to represent both audible events and their sources without requiring separate data structures.

#### Descriptor Object

| Property | Type     | Description                                                                                            |
| -------- | -------- | ------------------------------------------------------------------------------------------------------ |
| `type`   | `String` | Semantic role of the descriptor, such as `"quality"`, `"action"`, `"manner"`, or `"affectiveQuality"`. |
| `value`⬓  | `String` | Descriptive value associated with the anchor.                                                          |

The descriptor vocabulary is intentionally extensible. Renderers should not assume that the order of descriptors corresponds to their relative importance or necessarily to their surface order in a particular language.

#### Example

The following example demonstrates both sound-centred and source-centred descriptions of footsteps approaching.

```json
"descriptionUnits": [
  {
    "anchor": {
      "type": "sound",
      "value": "footsteps"
    },
    "descriptors": [
      {
        "type": "quality",
        "value": "heavy"
      },
      {
        "type": "action",
        "value": "approach"
      }
    ],
    "displayText": "Heavy footsteps approach"
  },
  {
    "anchor": {
      "type": "person",
      "value": "person"
    },
    "descriptors": [
      {
        "type": "action",
        "value": "walks"
      },
      {
        "type": "manner",
        "value": "heavily"
      }
    ],
    "displayText": "A person walks heavily"
  }
]
```

The first unit describes the audible footsteps, while the second describes the person producing them. Both describe the same underlying event from different perspectives.

A rendering system could use either description, provided the information is available, or potentially combine them into a more detailed caption.

---

### Sound Effect Segments (`segments`)

A `SoundEffect` block may contain one or more timed segments representing changes within a longer sound effect event.

Segments allow a continuous or related sequence of sounds to be represented as a single block while preserving changes in their characteristics, actions, spatial properties or descriptions over time.

For example, segments may represent:

- Footsteps beginning slowly and gradually accelerating.
- An alarm starting quietly and becoming louder.
- An engine starting, idling and then revving.
- A sequence of related impacts or mechanical sounds.
- A sound moving through the scene or becoming associated with a visible source.

#### Sound Effect Segment Object

Each `SoundEffectSegment` specifies a time interval within the parent block and may provide properties that override the corresponding block-level values.

| Property           | Type                     | Description                                                                                      |
| ------------------ | ------------------------ | ------------------------------------------------------------------------------------------------ |
| `timeStart`        | `String`                 | Start time of the segment, using the same timestamp format as other blocks.                      |
| `timeStop`         | `String`                 | End time of the segment, using the same timestamp format as other blocks.                        |
| `function`         | `Array<String>`          | Optional override of the functions served by the sound. |
| `displayText`⬓      | `String`                 | Optional authored description specific to the segment.   |
| `descriptionUnits` | `Array<DescriptionUnit>` | Optional structured descriptions of the sounds, sources or actions occurring within the segment. |
| `sonicDescription` | `Object`                 | Optional override of the sound's perceptual characteristics. Uses common `sonicDescription` property.  |
| `source`           | `Object`                 | Optional override of the sound's spatial or diegetic properties. Uses the common `source` object.|
| `importance`       | `Enum`                | Optional override of the sound's importance. Uses the common `importance` property. |

#### Inheritance and Overrides

Segments follow the same inheritance model as Music.

Properties defined at block level apply throughout the event unless overridden by a segment. When a segment provides a nested object, only the explicitly supplied properties override the corresponding block-level properties. Other properties continue to inherit from the parent block.

For example, a block may describe an engine as `QUIET`, while a later segment overrides its loudness to `LOUD` as the engine revs.

This allows changes to be represented without repeating information that remains consistent throughout the event.

#### Example (`segments`)

The following example represents an engine starting, idling and then revving.

```json
{
  "type": "SoundEffect",
  "timeStart": "00:01:10.000",
  "timeStop": "00:01:18.000",
  "displayText": "An engine starts, idles, then revs loudly",

  "source": {
    "isDiegetic": true,
    "visualPresence": "CLEARLY_IN_FRAME",
    "locationDescription": "A car parked in the foreground"
  },

  "sonicDescription": {
    "relativeLoudness": "MEDIUM",
    "description": "Low mechanical rumbling"
  },

  "segments": [
    {
      "timeStart": "00:01:10.000",
      "timeStop": "00:01:12.000",
      "displayText": "The engine starts",
      "descriptionUnits": [
        {
          "anchor": {
            "type": "object",
            "value": "engine"
          },
          "descriptors": [
            {
              "type": "action",
              "value": "starts"
            }
          ]
        }
      ]
    },

    {
      "timeStart": "00:01:12.000",
      "timeStop": "00:01:15.000",
      "displayText": "The engine idles",
      "descriptionUnits": [
        {
          "anchor": {
            "type": "object",
            "value": "engine"
          },
          "descriptors": [
            {
              "type": "action",
              "value": "idles"
            }
          ]
        }
      ]
    },
    
    {
      "timeStart": "00:01:15.000",
      "timeStop": "00:01:18.000",
      "displayText": "The engine revs loudly",
      "sonicDescription": {
        "relativeLoudness": "LOUD"
      },
      "descriptionUnits": [
        {
          "anchor": {
            "type": "object",
            "value": "engine"
          },
          "descriptors": [
            {
              "type": "action",
              "value": "revs"
            }
          ]
        }
      ]
    }
  ],

  "metadata": {
    "blockID": "550e8400-e29b-41d4-a716-446655440003",
    "author": "JaneDoe_Editor",
    "createdAt": "2026-07-01T14:30:00Z",
    "updatedAt": "2026-07-01T15:10:00Z"
  }

}
```

The parent block identifies the overall sound event and provides properties shared across its duration.

Each segment describes a distinct phase of the event. The final segment overrides the block-level loudness while inheriting the remaining properties.

---

### Full Example (`SoundEffect`)

The following fictional example demonstrates a `SoundEffect` block representing an initially unidentified mechanical sound that gradually becomes recognisable as an approaching helicopter. The helicopter moves into the foreground, where a mounted Gatling gun begins spinning up before the helicopter accelerates towards the viewer and opens fire.

The example demonstrates how a sound effect can develop over time, both acoustically and narratively. It also illustrates how structured captions can preserve the gradual identification of a sound source rather than revealing its identity immediately.

The example includes:

- Block-level timing, importance and function.
- Changes in the identification and visual prominence of a sound source.
- Spatial movement and changing audible characteristics.
- Sound-centred and source-centred descriptions.
- Multiple related sounds, including continuous rotor noise and a new mechanical sound.
- Authored natural-language descriptions.
- Timed segments with property inheritance and overrides.

The following example describes a sound that develops from a faint mechanical whirring into a recognisable helicopter rotor, accompanied by an increasingly high-pitched mechanical whine and rapid bursts of gunfire.

```json
{
  "type": "SoundEffect",
  "timeStart": "00:00:00.000",
  "timeStop": "00:00:25.000",
  "source": {
    "isDiegetic": true,
    "visualPresence": "NOT_IN_FRAME"
  },
  "importance": "VERY_IMPORTANT",
  "function": ["SET_MOOD_TONE", "CONVEY_PRESENCE_ABSENCE_PLACE_TIME"],
  "sonicDescription": {
    "description": "A mechanical sound develops into a loud, rhythmic rotor noise, joined by a rising metallic whine and rapid explosive bursts.",
    "relativeLoudness": "LOUD",
    "frequencyRangeEnergies": {
      "125": "high",
      "250": "high",
      "500": "medium-high",
      "1k": "medium",
      "2k": "medium-low",
      "3k": "low",
      "4k": "low",
      "6k": "low",
      "8k": "low",
      "10k": "low"
    }
  },
  "segments": [
    {
      "timeStart": "00:00:00.000",
      "timeStop": "00:00:04.000",
      "importance": "SOMEWHAT_IMPORTANT",
      "function": ["SET_MOOD_TONE"],
      "sonicDescription": {
        "description": "A faint, low mechanical whirring with an uneven, pulsing rhythm.",
        "relativeLoudness": "QUIET"
      },
      "displayText": "A faint mechanical whirring.",
      "descriptionUnits": [
        {
          "anchor": {
            "type": "SOUND",
            "value": "mechanical whirring"
          },
          "descriptors": [
            {
              "type": "LOUDNESS",
              "value": "faint"
            },
            {
              "type": "RHYTHM",
              "value": "unevenly pulsing"
            }
          ]
        }
      ]
    },
    {
      "timeStart": "00:00:04.000",
      "timeStop": "00:00:08.000",
      "importance": "MODERATELY_IMPORTANT",
      "function": ["CONVEY_PRESENCE_ABSENCE_PLACE_TIME"],
      "sonicDescription": {
        "description": "The whirring grows louder and develops a distinct, rhythmic chopping quality.",
        "relativeLoudness": "MEDIUM"
      },
      "displayText": "The whirring grows into a rhythmic chopping sound.",
      "descriptionUnits": [
        {
          "anchor": {
            "type": "SOUND",
            "value": "mechanical whirring"
          },
          "descriptors": [
            {
              "type": "RHYTHM",
              "value": "rhythmic chopping"
            },
            {
              "type": "LOUDNESS",
              "value": "growing louder"
            }
          ]
        }
      ]
    },
    {
      "timeStart": "00:00:08.000",
      "timeStop": "00:00:12.000",
      "source": {
        "locationDescription": "Helicopter overhead"

      },
      "importance": "EXTREMELY_IMPORTANT",
      "function": ["CONVEY_PRESENCE_ABSENCE_PLACE_TIME", "CONVEY_ACTION_EVENT"],
      "sonicDescription": {
        "description": "Loud helicopter rotors produce a deep, repetitive chopping sound.",
        "relativeLoudness": "LOUD"
      },
      "displayText": "Helicopter rotors thrum loudly overhead.",
      "descriptionUnits": [
        {
          "anchor": {
            "type": "SOURCE",
            "value": "helicopter rotors"
          },
          "descriptors": [
            {
              "type": "SOUND",
              "value": "deep, repetitive chopping"
            },
            {
              "type": "LOUDNESS",
              "value": "loud"
            }
          ]
        }
      ]
    },
    {
      "timeStart": "00:00:12.000",
      "timeStop": "00:00:16.000",
      "importance": "VERY_IMPORTANT",
      "function": ["SET_MOOD_TONE", "REVEAL_NARRATIVE_INFORMATION"],
      "sonicDescription": {
        "description": "A rapid metallic whirring emerges beneath the rotor noise, rising steadily in pitch.",
        "relativeLoudness": "MEDIUM",
        "frequencyRangeEnergies": {
          "125": "low",
          "250": "low",
          "500": "low",
          "1k": "medium-low",
          "2k": "medium",
          "3k": "medium-high",
          "4k": "high",
          "6k": "high",
          "8k": "high",
          "10k": "medium-high"
        }
      },
      "displayText": "A metallic whine rises beneath the rotor noise.",
      "descriptionUnits": [
        {
          "anchor": {
            "type": "SOUND",
            "value": "metallic whirring"
          },
          "descriptors": [
            {
              "type": "PITCH",
              "value": "steadily rising"
            },
            {
              "type": "TIMBRE",
              "value": "metallic"
            }
          ]
        }
      ]
    },
    {
      "timeStart": "00:00:16.000",
      "timeStop": "00:00:20.000",
      "importance": "EXTREMELY_IMPORTANT",
      "function": ["SET_MOOD_TONE", "REVEAL_NARRATIVE_INFORMATION"],
      "sonicDescription": {
        "description": "The metallic whine becomes faster and sharper, layered over the continuous rotor thrum.",
        "relativeLoudness": "LOUD",
        "frequencyRangeEnergies": {
          "125": "low",
          "250": "low",
          "500": "low",
          "1k": "medium-low",
          "2k": "medium",
          "3k": "medium-high",
          "4k": "high",
          "6k": "high",
          "8k": "high",
          "10k": "medium-high"
        }
      },
      "displayText": "The metallic whine intensifies over the thundering rotors.",
      "descriptionUnits": [
        {
          "anchor": {
            "type": "SOUND",
            "value": "metallic whine"
          },
          "descriptors": [
            {
              "type": "PITCH",
              "value": "high and rising"
            },
            {
              "type": "INTENSITY",
              "value": "increasing"
            }
          ]
        }
      ]
    },
    {
      "timeStart": "00:00:20.000",
      "timeStop": "00:00:25.000",
      "importance": "EXTREMELY_IMPORTANT",
      "function": ["CONVEY_ACTION_EVENT"],
      "sonicDescription": {
        "description": "A rapid succession of sharp, explosive cracks erupts over the continuous mechanical roar.",
        "relativeLoudness": "LOUD"
      },
      "displayText": "Rapid gunfire rattles over the roaring rotors.",
      "descriptionUnits": [
        {
          "anchor": {
            "type": "SOURCE",
            "value": "gunfire"
          },
          "descriptors": [
            {
              "type": "SOUND",
              "value": "sharp explosive cracks"
            },
            {
              "type": "RHYTHM",
              "value": "rapid succession"
            }
          ]
        }
      ]
    }
  ],


  "metadata": {
    "blockID": "550e8400-e29b-41d4-a716-446655440004",
    "author": "JaneDoe_Editor",
    "createdAt": "2026-10-10T14:00:00Z",
    "updatedAt": "2026-10-10T14:05:00Z"
  }
}

```

#### Interpretation

The example demonstrates the progression of an auditory event through six phases:

1. **Unidentified sound:** A faint, low mechanical whirring is audible. The caption describes its characteristics without prematurely identifying the source.
2. **Developing sound:** The whirring grows louder and develops a more distinct, rhythmic chopping quality.
3. **Source identification:** The sound becomes recognisable as helicopter rotors, producing a loud, repetitive thrum.
4. **Additional sound:** A rapid metallic whirring emerges beneath the continuing rotor noise, gradually increasing in pitch.
5. **Increasing intensity:** The metallic whine becomes faster and sharper, layered over the continuous rotor sound.
6. **Gunfire:** Rapid, explosive cracks become audible alongside the continuing mechanical roar.

The parent `SoundEffect` block represents the overall event, while individual segments describe how its audible characteristics, source identification, spatial properties, importance and narrative function develop over time.

The example demonstrates both **sound-centred** descriptions, such as the unidentified mechanical whirring and metallic whine, and **source-centred** descriptions, such as helicopter rotors and gunfire.

The `function` property distinguishes between sounds that establish mood or presence, reveal narrative information, and communicate actions or events. These functions may change as the sound develops.

Segment-level values override corresponding block-level properties. For nested objects, only explicitly supplied properties are overridden, while other values continue to be inherited.

The example deliberately omits `soundRecognisedDetails`, as it describes generic helicopter and weapon sounds rather than a particular recording or recognisable sound associated with a specific work. However, if the example instead featured the distinctive sound of a TIE fighter from _Star Wars_, `soundRecognisedDetails` could identify the sound and its fictional origin. This would help distinguish a culturally recognisable sound effect from a generic description of an engine or spacecraft, while `sonicDescription` would continue to describe its audible characteristics.

## Misc

*Inherits from:* [`Block`](#block)

The `Misc` class represents caption information that is not directly present in the audio. Most often this is non-speech visual information, such as a translation of a sign written in another language, a correction of something stated on screen, or a news headline. Misc blocks may also carry information that a captioner or researcher chooses to add for a particular audience, such as descriptions of important visual events for viewers with low vision.

Misc is intentionally open. It gives captioners and researchers a place to experiment with new kinds of caption content without requiring a new class for every idea. If 

### Block-Level Properties

| Property | Type | Description |
|---|---|---|
| `informationType` | `Array<String>` | The context or purpose of the text, such as a translation or a caption credit. |
| `textContent` | `Object` | The text of the Misc block in its original language, along with any translations. |

---

### Information Type (`informationType`)

`informationType` describes why the Misc block exists or the role of the information.

The field is purposely open for experimentation. Captioners and researchers may define their own values (e.g., `COGNITIVE_ACCESS`, a value a researcher might add for a study on simplified captions).

Suggested values are:

- `DIRECTORIAL_ASIDE`
- `CORRECTION`
- `TRANSLATION`
- `ON_SCREEN_TEXT`
- `EXTRA_CONTEXT`
- `IMPLIED_MEANING`
- `LOW_VISION_ACCESS`
- `ATTRIBUTION`
- `ADVERT`

Further values may be added as the specification develops. Multiple values can be used in an array.

#### Example (`informationType`)

```json
"informationType": ["CORRECTION", "EXTRA_CONTExT"]
```

---

### Text Content Object (`textContent`)

`textContent` contains the text displayed by the Misc block. It follows the same structure as the `lexicalContent` object in `Speech`.

| Property | Type | Description |
|---|---|---|
| `original`⬓ | `Object` | The text in its primary language, keyed by ISO language code. |
| `translations`⬓ | `Object` | Optional translations, keyed by ISO language code. |
| `isBurnedIn`   | `Boolean` | `true` if the lyrics are already displayed as part of the source video. |


#### Example (`textContent`)

```json
"textContent": {
  "original": {
    "en": "Actually the 400 series"
  },
  "translations": {
    "es": "En realidad, la serie 400"
  },
  "isBurnedIn": false
}
```

---

### Full Example (`Misc`)

```json
{
  "type": "Misc",
  "timeStart": "00:03:05.000",
  "timeStop": "00:03:08.000",

  "informationType": "TRANSLATION",

  "textContent": {
    "original": {
      "en": "The White Rabbit"
    },
    "translations": {
      "pt-BR": "O Coelho Branco"
    }
  },

  "notes": "Translates the German pub sign 'Das Weiße Kaninchen' shown above the door.",

  "tags": [
    "#signage"
  ],

  "metadata": {
    "blockID": "550e8400-e29b-41d4-a716-446655440005",
    "author": "JaneDoe_Editor",
    "createdAt": "2026-10-10T14:00:00Z",
    "updatedAt": "2026-10-10T14:05:00Z"
  }
}
```

# Design Principles

The initial version of the Rich Captioning Specifications was designed by Benjamin Gorman, Caluã de Lacerda Pataca, Saad Hassan, and Lloyd May. They attempted to follow the following design principles while constructing the first version:

- **Technology-aware approach:**
  - We are imagining this format from scratch and are assuming a translation/interpretation layer exists to transform an RC file into WebVTT, SRT, etc.
  - While imagining the format from scratch, where two options seem equally valid, we choose the one that interacts most favorably with existing caption formats.

- **Descriptive rather than prescriptive:**
  - We want to describe what is happening as well as the creator’s intent where possible. We do not want to enforce any regulatory or regional guidelines (e.g., FCC, Ofcom, etc.).

- **Stylization is out-of-scope:**
  - Things that affect stylization (colour, bold, exact placement on screen, etc.) are out-of-scope. Those visual decisions are deferred to the interpreter/translator program.

- **Property vs. Class distinction:**
  - If a characteristic is exclusive, it is a _class_; otherwise, it is a _property_.

- **Separation of structure and use case:**
  - Classes, properties, and attributes are distinct from use cases. For example, _"For hearing aid users"_ is a use case, not something to be directly included in the file.

- **Sparsity by default:**
  - Most of the time, fields will be empty (similar to standard JSON behavior).

- **Backward compatibility (Can't break VTT):**
  - The file, or the output after the file has been interpreted, must be able to be fed directly into an older, legacy player and still function.

- **When in doubt, include:**
  - This spec sheet is primarily for research applications. We don't yet know which of these will be used and which won't. We include it all at this stage, and will trim things down at a later stage. 

# Bibliography 

Sridhar, Sripathi, et al. "MixCards: Evaluating Structured Descriptions of Multi-Source Sound Scenes." arXiv preprint arXiv:2610.38276 (2026).

# Change Log

