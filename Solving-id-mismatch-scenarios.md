### The community member identifier is wrong.
In this scenario the data from Avni has already synced for this person onto Bahmni. Since the id is wrong it has synced to a wrong person in Bahmni where the ids involved here are correct. Simply changing the ID in Avni will only update the community registration data in Bahmni against the wrong person hence please follow the steps below to fix such mistakes.
1. [Shutdown the integration service](./Manage-integrator-service)
2. [Delete](./sqls/delete-avni-records-for-a-patient.sql) (not void) all the Avni visits, encounters, obs, and visit attributes belonging to this person.
