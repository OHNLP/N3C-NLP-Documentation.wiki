We would like to document the steps for the deidentification of clinical narratives for N3C. 

## Prerequisites
- Java 8
- A database connection with login credentials 
- The corresponding JDBC Driver

## Setup

We are using the [notes-deidentification](https://bitbucket.org/MCW_BMI/notes-deidentification-standalone/src/master/) tool developed by the 
Medical College of Wisconsin Biomedical Informatics team.  

The minimal requirements of the columns for the deid algorithm includes `id`, `note_text` and `date_off` defined as: 

  - `id`: unique note identifier
  - `note_text`: text to be de-identified.
  - `date_off`: numeric offset for date de-identification, e.g., -15 t0 +15. Set to zero to not de-id dates.

Given the name of the output table, the notes with PHI removed will be generated as the `deid_note_text` column.

## Run

Run `runDid.sh` with the filled variables and the output notes can be found at the table named by `deidnotestablename`. 
