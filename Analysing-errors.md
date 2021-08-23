## Scenarios
### If there is a community member in Avni, but the same person is not present in Bahmni
- If you are looking at this community member from the Avni database (and not the app) then please make sure that the individual is not voided before analysing further.
- Get the uuid of the individual from the database (query below). Use this uuid to find if there are any errors for this individual in the integration system via the user interface.

### If there is a patient in Bahmni, but the corresponding person/patient not present in Avni
- Get the uuid of the patient from the database (query below). Use this uuid to find if there are any errors for this individual in the integration system via the user interface.

### If there is an encounter in Bahmni, but the corresponding encounter is not present in Avni
- Get the uuid of the encounter from the database (query below). Use this uuid to find if there are any errors for this individual in the integration system via the user interface.


## Useful queries
**[Avni] Get individual's uuid by giving individual identifier**

`select uuid from individual where individual.observations ->> 'c9e64f06-23ac-47dc-b7e4-c93b819f52ce' = '03042906'`

**[OpenMRS] Get patient's uuid by giving patient identifier**

`select p2.uuid from patient_identifier
join patient p on patient_identifier.patient_id = p.patient_id
join person p2 on p.patient_id = p2.person_id
where identifier = 'TRI03070505';`

**[OpenMRS] Get encounter's uuids by giving patient identifier**

`select e.uuid, et.name, e.date_created, e.date_changed from patient_identifier
join patient p on patient_identifier.patient_id = p.patient_id
join person p2 on p.patient_id = p2.person_id
join encounter e on e.patient_id = p.patient_id
join encounter_type et on et.encounter_type_id = e.encounter_type
where identifier = 'TRI04021601' and et.name not like '%[Avni]%';`

## Explanation of different type of errors and action required to fix them

### Avni to Bahmni

**NoPatientWithId**

This error is recorded when child entity types is either of enrolment, general/program encounter. If the individual sync previously failed then you will see this error. 

**PatientIdChanged**

This is likely to be a rare error. If previous Individual was synced to Bahmni successfully. But after this sync in Avni the identifier value was modified by the user.

**SubjectIdNull**

The individual in Avni has no identifier.

### Bahmni to Avni

**NotACommunityMember**
- A patient could not be processed and error was created for it.
- During error record reprocessing, the identifier has been changed such that the patient is not a community member anymore.
- These records are not reprocessed after the above happens.

**NoSubjectWithId**

There is no individual in Avni with the same identifier.

**SubjectIdChanged**
- A patient was processed successfully and saved to Avni.
- The same patient record was updated in Avni in such a way that its identifier was changed.

**MultipleSubjectsWithId**

There are more than one non-voided individuals in Avni for the same identifier.

### Error Processing (in both directions)

**EntityIsDeleted**

- An any entity could not be processed and error was created for that entity.
- During error record reprocessing the sync process tried to look up this entity in the source system but cannot find it anymore.
- These records are not reprocessed after the above happens.
