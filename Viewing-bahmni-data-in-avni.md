- Since Avni doesn't have anything like a visit, there is no demarcation of data in Avni by visit. Visit attributes in Bahmni are not synced to Avni as these data are specific to hospital usage only and not relevant to the field health workers.

- Bahmni patient registration data is available `Bahmni Patient Registration` general encounter type with form name as `Bahmni Patient Registration`

- The lab results and drug prescriptions are available as general encounter types as `Lab Results (Hospital)` and `Drug Prescriptions (Hospital)`.

- The rest of the Bahmni forms in Avni are put under a program (enrolment) or as general encounter. If there is a program in Avni that maps to the Bahmni form then such a form is a program encounter. If the form belongs to no specific program (like discharge summary) then such data is available as a general encounter.