### Key information
* **When:** April 5-7, 2016
* **Where:** The MITRE Corporation, 202 Burlington Rd., Bedford, MA

### [Roles](https://github.com/fhir-crucible/scenarios/wiki/Scenario-1:-John-Proctor-(Roles))

[Role Details](https://github.com/fhir-crucible/scenarios/wiki/Scenario-1:-John-Proctor-(Roles))

| Role                        | Participants  |
| --------------------------- |         -----:|
| [Hospital](https://github.com/fhir-crucible/scenarios/wiki/Scenario-1:-John-Proctor-(Roles)#hospital)                    |               |
| [PCP Office](https://github.com/fhir-crucible/scenarios/wiki/Scenario-1:-John-Proctor-(Roles)#pcp-office)                  |               |
| [Health Information Exchange](https://github.com/fhir-crucible/scenarios/wiki/Scenario-1:-John-Proctor-(Roles)#health-information-exchange) |               |
| [Nursing Home](https://github.com/fhir-crucible/scenarios/wiki/Scenario-1:-John-Proctor-(Roles)#nursing-home)                |               |
| [Home Health Agency](https://github.com/fhir-crucible/scenarios/wiki/Scenario-1:-John-Proctor-(Roles)#nursing-home)          |               |

### [Discharge Summary](https://github.com/fhir-crucible/scenarios/wiki/Scenario-1:-John-Proctor-(Discharge Summary))

### Scenario Details
#### Scene 1 - The Hospital
John Proctor is a 68 year old man with known diabetes, high blood pressure, and high cholesterol. He suffered a heart attack in his home and was brought to the Hospital by ambulance. Upon arrival at the Hospital, he was taken to the Emergency Room, where the diagnosis of ST-elevation myocardial infarction (MI) was confirmed and he was stabilized. He was quickly transferred from the Emergency Room to the “Cath Suite,” a specially equipped Operating Room. There he underwent Percutaneous Transluminal Coronary Angiography and Intervention (PTCA or PCI), wherein stents were introduced via catheter into his bloodstream and used to reopen the arteries in his heart that were blocked during his heart attack. After the procedure, he was taken to the Cardiac Intensive Care Unit to recover. Information about John’s Past Medical History, Medications and Allergies was obtained from the Health Information Exchange. While in the ICU, John developed congestive heart failure (CHF) as a complication of his MI. Diagnostic procedures were performed, including a Chest X-Ray and a Trans-Thoracic Echocardiogram. A concerning lung nodule was discovered. Medications were added and changed as a result of his PCI and new diagnosis of CHF. When John’s condition improved sufficiently, he was transferred from the ICU to the “Med-Surg” Floor of the hospital. On the Med-Surg Floor, further changes were made to John’s Medications, he was evaluated by the Hospital Physical Therapist and the Hospital Discharge Planner, and he was prepared for transfer to a Nursing Home to continue his recovery. A Discharge Summary was prepared by the Hospitalist Physician on the Med-Surg floor summarizing: the key events of John’s hospitalization, including new diagnoses, the implantation of two medical devices, and relevant diagnostic imaging findings; a plan of care that can be implemented by the accepting Nursing Home; some short, medium, and long term health goals; an allergy and medication list current at the time of his discharge from the hospital; and issues that John’s Primary Care Physician will need to consider in the future. The content of the Discharge Summary was transmitted to the Nursing Home and the Health Information Exchange (HIE). 

#### Scene 2 - The Nursing Home
John was transferred from the Hospital to the Nursing Home. At the Nursing Home, he was assessed by the Medical Director, a physician, who made changes to his medication regimen. John was also assessed by a Physical Therapist who initially implemented the treatment plan recommended by the hospital Physical Therapist. The Nursing Home Physical Therapist later updated John’s treatment plan based on his progress and made recommendations for his continued physical therapy at home. The Discharge Planner at the Nursing Home assessed John and arranged for him to have Home Health Services after discharge from the Nursing Home, including physical therapy and skilled nursing. The Discharge Planner transmitted a referral for Physical Therapy and Skilled Nursing to the Home Health Agency. The Home Health Agency generated Orders for physical therapy and skilled nursing, which were transmitted to the Nursing Home. The Discharge Planner sent an Appointment Request to the Primary Care Physician’s Office on John’s behalf, which was accepted.

#### Scene 3 - The Home
John left the Nursing Home and returned to his Home for the first time since his MI. The day John arrived at Home, he was met there by a Home Health Nurse. The Home Health Nurse assessed John’s home environment and his educational needs and sent a request for additional Orders for Medication Teaching to John’s Primary Care Physician. The Home Health Nurse teaches John to use a Web-Enabled Scale that will transmit measurements of his body weight to the Primary Care Office and Home Health Agency on a daily basis. On the third day after returning home, John attended an appointment with his doctor at the Primary Care Physician’s Office. John’s Primary Care Physician performs a targeted history and physical examination and assesses the emotional and social impact of John’s new diagnoses. The Primary Care Physician reviews body weight measurements that John has been recording every morning since returning home, using a web-enabled scale. The Primary Care Physician reviews changes to John’s Care Plan, including Past Medical History, Problem List, and Goals, which were documented at the Hospital and obtained via the HIE. The Primary Care Physician noted that John’s discharge Medication list from the Hospital, obtained via the Health Information Exchange (HIE), did not match the Home Health Orders from the Nursing Home. The Primary Care Physician reconciles the discrepancy into an updated Medication list. The Primary Care Physician modifies the Order request submitted by the Home Health Nurse and sends the modified Order to the Home Health Agency, along with an updated list of Medications. 

### Sequence Diagram
Dynamic link: http://bit.ly/20Py28s  
Static link: http://bit.ly/23RDR86  

### Data Tables
Table 1. Request of Past Medical History, Problem List, Allergies and Medications from Hospital to HIE.  
Table 2. Transmission of Discharge Summary Elements from Hospital to HIE  
Table 3. Transmission of Discharge Summary Elements from Hospital to Nursing Home  
Table 4. Referral Request from Nursing Home to Home Health Agency  
Table 5. Orders Request from Home Health Agency to Nursing Home  
Table 6. Appointment Request from Nursing Home to Primary Care Physician’s Office  
Table 7. Orders Request from Home Health Agency to Primary Care Physician’s Office  
Table 8. Transmission of Daily Weight from Web-Enabled Scale to Primary Care Physician’s Office  
Table 9. Request of Discharge Summary Elements from Primary Care Physician’s Office to HIE  
Table 10. Transmission of Modified Orders from Primary Care Physician’s Office to Home Health Agency  