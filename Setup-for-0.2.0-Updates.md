This page is about setting up Anno-Milli after the 0.2.0 update. The major additional steps involve running the migrations to add new tables and then executing seed scripts for all the new tables. 

## Running the Migrations
- The first step would be to run the migrations to add new tables in the database. 
```
mix ecto.migrate
```

## Executing the Seed Scripts
All the seed scripts are in the separate "Scripts" module. All the scripts can be accessed at the `/lib/scripts` directory. 
We have added 2 new types of annotations, Agent-Annotations and Emotion-Annotations. After running the migrations, we have to seed the tables for these 2 additions. 

SOME OF THE SEEDING DATA FILES CAN BE FOUND HERE: https://drive.google.com/drive/folders/1cTWFTmE3klc7coufMxoERrF9cpnYOdiu?usp=sharing

### Emotion-Annotations
The file `seed_defined_emotions.ex` is for seeding the `defined_emotions` reference table that contains all the emotions' definitions. The annotations would refer to entries from this table to associate with an emotion.
- Create a new directory inside the static directory and then the seeding data file at "static/emotions_seed/emotions.json".
- The "emotions.json" file can be downloaded from the above-mentioned Google Drive link. 
- Then, open the interactive shell with 
```
iex -S mix phx.server
```
- Run the Script
```
Scripts.SeedDefinedEmotions.run() 
```

### LCNAF Vocab
This involves seeding 2 tables: one is the LCNAF_Types table, which is the truth reference of all the LCNAF types. The second one is the LCNAF vocab itself. 

#### Seeding LCNAF Types
- The seeding of the "lcnaf_types" table **should be done first** so that while seeding the vocab, entries can refer to the types. 
- For this, the seeing file is `seed_lcnaf_types.ex` in the `/lib/scripts` directory. 
- Before running the script, make sure to have a file at this location ( a new directory has to be created inside the static directory): "static/lcnaf_seed/lcnaf_types_seed.json".
- The "lcnaf_types_seed.json" can be downloaded from the above-provided Google Drive link. 
- Then, open the interactive shell with 
```
iex -S mix phx.server
```
- Run the Script
```
Scripts.SeedLcnafTypes.run() 
```
#### Seeding LCNAF Agents
- The seeding data for this can be downloaded from here: 
  - Direct download link: https://id.loc.gov/download/authorities/names.madsrdf.jsonld.gz
  - Download page link (Here go to Bulk Download-> Bulk Exports (MADS/RDF) -> JSONLD): https://id.loc.gov/authorities/names.html
- This will download a zip file that needs to be extracted before running the seeding script. 
- Store this file in the "Downloads" folder of your system itself (where the downloads are kept by default). The seeding script refers to the file from there directly. 
- The seed file for this is "seed_lcnaf_agents.ex". 
- Then, open the interactive shell with 
```
iex -S mix phx.server
```
- Run the Script
```
Scripts.SeedLcnafAgents.run() 
```
### Seed LCSH Subjects (from before 0.2.0)
This is not a new change that was introduced in the 0.2.0 update, but we are keeping this here for reference for seeding the LCSH subjects. 
- Subjects Download link (Bulk Download-> Bulk Exports (MADS/RDF) -> JSONLD): https://id.loc.gov/authorities/subjects.html
- Extract the downloaded zip file and keep it at this location: "static/subjects_seed/subjects.madsrdf.jsonld". The seed script will refer to the seeding data file from here. 
- The seeding file for subjects is "seed_subjects_23_06_25.ex".
- Then, open the interactive shell with 
```
iex -S mix phx.server
```
- Run the Script
```
Scripts.SeedSubjects230625.run() 
```

