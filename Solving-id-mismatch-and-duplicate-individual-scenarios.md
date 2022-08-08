### The community member identifier is wrong.
In this scenario, the data from Avni has already synced for this person onto Bahmni. Since the id is wrong it has synced to a wrong person in Bahmni where the ids involved are correct. Simply changing the ID in Avni will only update the community registration data in Bahmni against the wrong person hence please follow the steps below to fix such mistakes.

1. [Shutdown the integration service](./Manage-integrator-service)
2. [Delete](./sqls/delete-avni-records-for-a-patient.sql) (not void) all the Avni visits, encounters, obs, and visit attributes belonging to this person. Use the old identifier in these queries. Please follow all instructions at the top of SQL carefully. 
3. Change the ID in Avni for this person and save.
4. Fake update (save the record without changing anything manually) all entities in Avni (program enrolments,  program encounters, and general encounters).
5. Check whether the Avni records have been updated correctly using [this sql](./sqls/check-all-records-are-updated-in-avni.sql). You may put this SQL in Metabase questions.
6. Repeat steps 2 to 5 for other ids.
7. [Start the integration service](./Manage-integrator-service)

### There are two persons in with the same identifier in Avni (one from Bahmni and another one in Avni)
1. Follow step 1 as above
2. ....WIP....