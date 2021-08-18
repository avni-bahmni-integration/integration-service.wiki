You may want to make changes to forms in Avni or Bahmni, or add new forms there, or add new person attributes to Bahmni. This documentation explains the steps you should take when making these changes. In all the cases any form change requires change in both the systems and mapping to be created in integration database.

### Follow the following when making any changes to the mappings
- Stop integrator `systemctl stop abi.service`
- From abi-host directory run `sh start-with-sync-disabled.sh`
- Make changes to the mapping.
- Start integrator `systemctl start abi.service`

### Naming convention
- For any new form in Bahmni the forms and encounter types in Avni are named with (Hospital) suffix in the name.
- For any new form in Avni, the forms and encounter types in Bahmni are named with [Avni] suffix in the name.
- For any concept in Bahmni, the corresponding concept in Avni is named with [H] suffix.
- For any patient attribute in Bahmni, the corresponding concept in Avni is named with [HP] suffix.
- For any concept in Avni, the corresponding concept in Bahmni is named with [Avni] suffix.

### Addition of new program and its enrolment form in Avni
- Create a form in Bahmni (using the concept set approach)
- Create an encounter type in Bahmni

**Create following mapping in integration system using the user interface.**
- Mapping Group=ProgramEnrolment, Mapping Type=CommunityEnrolment_EncounterType, Avni value=Name of program, Bahmni value=UUID of encounter type
- Mapping Group=ProgramEnrolment, Mapping Type=CommunityEnrolment_BahmniForm, Avni value=Name of enrolment form, Bahmni value=UUID of form concept
- *(for each concept in the form, if not already mapped)* Mapping Group=Observation, Mapping Type=Concept, Avni value=Name of the concept, Bahmni value=UUID of the concept, Select coded if it is a coded concept

### Addition of new program encounter form in Avni
- Create a form in Bahmni (using the concept set approach)
- Create an encounter type in Bahmni

**Create following mapping in integration system using the user interface.**
- Mapping Group=ProgramEncounter, Mapping Type=CommunityEncounter_EncounterType, Avni value=Name of encounter type, Bahmni value=UUID of encounter type
- Mapping Group=ProgramEncounter, Mapping Type=CommunityEncounter_BahmniForm, Avni value=Name of encounter form, Bahmni value=UUID of form concept
- *(for each concept in the form, if not already mapped)* Mapping Group=Observation, Mapping Type=Concept, Avni value=Name of the concept, Bahmni value=UUID of the concept, Select coded if it is a coded concept


### Addition of new form in Bahmni outside any program
- Create a form in Avni
- Create an encounter type in Avni

**Create following mapping in integration system using the user interface.**
- Mapping Group=GeneralEncounter, Mapping Type=EncounterType, Avni value=Name of encounter type, Bahmni value=UUID of encounter type
- *(for each concept in the form, if not already mapped)* Mapping Group=Observation, Mapping Type=Concept, Avni value=Name of the concept, Bahmni value=UUID of the concept, Select coded if it is a coded concept


### Modification to existing form in Avni
- *(for each concept in the form, if not already mapped)* Mapping Group=Observation, Mapping Type=Concept, Avni value=Name of the concept, Bahmni value=UUID of the concept, Select coded if it is a coded concept

### Modification to existing form in Bahmni
- *(for each concept in the form, if not already mapped)* Mapping Group=Observation, Mapping Type=Concept, Avni value=Name of the concept, Bahmni value=UUID of the concept, Select coded if it is a coded concept

## Supporting queries to get information from Bahmni


## Supporting queries to get information from Avni (to be used from metabase in Avni)
