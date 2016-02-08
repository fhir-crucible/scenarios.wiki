## Purpose
The HL7 FHIR working specification offers the promise of a standardized API for dynamic real-time access to computable healthcare data – delivering the correct and relevant patient data to healthcare practitioners at the point of care precisely when it is needed. However, while community testing has focused on strict adherence to the requirements of the FHIR specification at FHIR Connectathons, the integration and interoperability of end-to-end clinical scenarios has not yet been comprehensively addressed. The purpose of this exercise is to expand the focus of FHIR community testing to include interoperability and integration testing of dynamic real-time clinical scenarios.

The exercise will focus on managing the data associated with a patient's discharge summary during the transition of care from the inpatient setting to the primary care physician, as well as incorporating patient device data. In particular, this synthetic patient suffered a myocardial infarction and was diagnosed with acute congestive heart failure.

Participants will engage in a three-day on-site session on the MITRE Bedford, MA campus aimed at bringing together FHIR tools and clinical processes to explore the transition of care clinical scenario.

## Scenario 1: John Proctor

### Key information
* **When:** April 5-7, 2016
* **Where:** The MITRE Corporation, 202 Burlington Rd., Bedford, MA

### Next Steps
We are currently aligning participants with various roles in the scenario. The following are the currently identified roles.

| Role                        | Participants  |
| --------------------------- |         -----:|
| Hospital                    |               |
| PCP Office                  |               |
| Health Information Exchange |               |
| Nursing Home                |               |
| Home Health Agency          |               |

#### Hospital
The hospital is responsible for the initial treatment of the patient through the generation of the discharge summary. This includes:
* Establishing a medical record for a new patient
* Requesting existing patient information from the **Health Information Exchange**
* Updating the medical record based on treatment
* Preparing the patient's discharge summary
* Transmitting the discharge summary to the **Nursing Home**
* Transmitting the discharge summary to the **Health Information Exchange**

#### PCP Office
The PCP is responsible for coordinating care of the patient after discharge to home. The first PCP visit occurs after the MI event and subsequent discharge. The PCP office is responsible for:
* Establishing a medical record for an existing patient
* Transmitting the initial patient data to the **Health Information Exchange** prior to the patient's initial hospitalization
* Accepting an appointment request from the **Nursing Home**
* Querying the HIE for discharge information from the **Hospital** and **Nursing Home**
* Reconciling medication discrepancy between the **Hospital** and **Home Health Agency**
* Accepting orders for Medication Teaching from the **Home Health Agency**
* Accepting body weight measurements from web-enabled scale

#### Health Information Exchange
The Health Information exchange is responsible for providing a hub for the exchange of patient data.  The HIE receives initial patient information prior to the MI event then provides and maintains patient information throughout the scenario.  The HIE is responsible for:
* Accepting initial patient data from the **Primary Care Physician**
* Responding to query for initial patient data from the **Hospital**
* Accepting discharge summaries from the **Hospital** and **Nursing Home**
* Responding to query for updated patient data from the **Primary Care Physician**

#### Nursing Home
The Nursing Home provides care for the patient after discharge from the hospital through discharge to home. The Nursing Home is responsible for:
* Establishing a medical record for a new patient
* Accepting the discharge summary from the **Hospital**
* Updating the patient's record based on changes during care at the **Nursing Home**
* Transmitting referrals to the **Home Health Agency**
* Accepting orders from the **Home Health Agency**
* Generating an appointment request for the **Primary Care Physician**
* Generating an updated discharge summary for transmission to the **Home Health Agency** and **Health Information Exchange**

#### Home Health Agency
The Home Health Agency manages the care for the patient at Home.  The Home Health Agency is responsible for:
* Establishing a medical record for a new patient
* Accepting the discharge summary from the **Nursing Home**
* Updating the patient's record based on changes during care at the **Nursing Home**
* Accepting referrals from the **Nursing Home**
* Transmitting orders for Medication Teaching to the **Primary Care Physician**
* Transmitting orders to the **Nursing Home**

### Scenario Details
#### Scene 1 - The Hospital
John Proctor is a 68 year old man with known diabetes, high blood pressure, and high cholesterol. He suffered a heart attack in his home and was brought to the Hospital by ambulance. Upon arrival at the Hospital, he was taken to the Emergency Room, where the diagnosis of ST-elevation myocardial infarction (MI) was confirmed and he was stabilized. He was quickly transferred from the Emergency Room to the “Cath Suite,” a specially equipped Operating Room. There he underwent Percutaneous Transluminal Coronary Angiography and Intervention (PTCA or PCI), wherein stents were introduced via catheter into his bloodstream and used to reopen the arteries in his heart that were blocked during his heart attack. After the procedure, he was taken to the Cardiac Intensive Care Unit to recover. Information about John’s Past Medical History, Medications and Allergies was obtained from the Health Information Exchange. While in the ICU, John developed congestive heart failure (CHF) as a complication of his MI. Diagnostic procedures were performed, including a Chest X-Ray and a Trans-Thoracic Echocardiogram. A concerning lung nodule was discovered. Medications were added and changed as a result of his PCI and new diagnosis of CHF. When John’s condition improved sufficiently, he was transferred from the ICU to the “Med-Surg” Floor of the hospital. On the Med-Surg Floor, further changes were made to John’s Medications, he was evaluated by the Hospital Physical Therapist and the Hospital Discharge Planner, and he was prepared for transfer to a Nursing Home to continue his recovery. A Discharge Summary was prepared by the Hospitalist Physician on the Med-Surg floor summarizing: the key events of John’s hospitalization, including new diagnoses, the implantation of two medical devices, and relevant diagnostic imaging findings; a plan of care that can be implemented by the accepting Nursing Home; some short, medium, and long term health goals; an allergy and medication list current at the time of his discharge from the hospital; and issues that John’s Primary Care Physician will need to consider in the future. The content of the Discharge Summary was transmitted to the Nursing Home and the Health Information Exchange (HIE). 

#### Scene 2 - The Nursing Home
John was transferred from the Hospital to the Nursing Home. At the Nursing Home, he was assessed by the Medical Director, a physician, who made changes to his medication regimen. John was also assessed by a Physical Therapist who initially implemented the treatment plan recommended by the hospital Physical Therapist. The Nursing Home Physical Therapist later updated John’s treatment plan based on his progress and made recommendations for his continued physical therapy at home. The Discharge Planner at the Nursing Home assessed John and arranged for him to have Home Health Services after discharge from the Nursing Home, including physical therapy and skilled nursing. The Discharge Planner transmitted a referral for Physical Therapy and Skilled Nursing to the Home Health Agency. The Home Health Agency generated Orders for physical therapy and skilled nursing, which were transmitted to the Nursing Home. The Discharge Planner sent an Appointment Request to the Primary Care Physician’s Office on John’s behalf, which was accepted.

#### Scene 3 - The Home
John left the Nursing Home and returned to his Home for the first time since his MI. The day John arrived at Home, he was met there by a Home Health Nurse. The Home Health Nurse assessed John’s home environment and his educational needs and sent a request for additional Orders for Medication Teaching to John’s Primary Care Physician. The Home Health Nurse teaches John to use a Web-Enabled Scale that will transmit measurements of his body weight to the Primary Care Office and Home Health Agency on a daily basis. On the third day after returning home, John attended an appointment with his doctor at the Primary Care Physician’s Office. John’s Primary Care Physician performs a targeted history and physical examination and assesses the emotional and social impact of John’s new diagnoses. The Primary Care Physician reviews body weight measurements that John has been recording every morning since returning home, using a web-enabled scale. The Primary Care Physician reviews changes to John’s Care Plan, including Past Medical History, Problem List, and Goals, which were documented at the Hospital and obtained via the HIE. The Primary Care Physician noted that John’s discharge Medication list from the Hospital, obtained via the Health Information Exchange (HIE), did not match the Home Health Orders from the Nursing Home. The Primary Care Physician reconciles the discrepancy into an updated Medication list. The Primary Care Physician modifies the Order request submitted by the Home Health Nurse and sends the modified Order to the Home Health Agency, along with an updated list of Medications. 

### Discharge Summary

| **Summary Data**            |                       |
| --------------------------- |                 -----:|
| Patient Name                |  Proctor, John        |
| Date of Birth               |  January 22, 1953     |
| Medical Record Number       |  3141592              |
| Admission date              |  10/31/2015           |
| Discharge date              |  11/06/2015           |
| Attending physician         |  Dr. Abigail Williams |
| Referring physician         |  Dr. John Hale        |
| Resident physician          |  Dr. Mary Warren      |

**Consulting physicians**
* Dr. Tom Danforth, Interventional Cardiology
* Dr. Ann Putnam, Cardiology

#####Discharge Diagnoses:
1. Acute ST-Elevation Myocardial Infarction
2. Coronary Artery Disease, status post Drug-eluting Stent Placement
3. Acute Congestive Heart Failure, systolic, ejection fraction 35-45%
4. Ischemic Cardiomyopathy, New
5. Hyperlipidemia, Mixed, Chronic
6. Hypertension, Chronic
7. Lung Nodule, Left Lower Lobe, New
8. Diabetes, Chronic
9. Tobacco Use Disorder, Chronic

#####Procedures performed this admission:
* Percutaneous Coronary Intervention, showing 95% blockage of the left main coronary artery and 100% blockage of the left circumflex coronary artery, with drug eluting stent placement at the left main coronary artery and the left circumflex coronary artery

#####Imaging studies performed this admission:
* Transthoracic Echocardiogram showing reduced left ventricular function, EF 35-45%, normal diastolic function, mild mitral regurgitation [other non-pertinent findings]
* Chest X-Ray, PA and Lateral, showing a 2 cm nodule with [mostly benign features] located near the superior segment of the left lower lobe of the lung. 

#####Hospital course: 
1. Acute ST-Elevation Myocardial Infarction  
   The patient presented with the acute onset of chest pain and alerted EMS within 2 hours of symptom onset. He was diagnosed with acute STEMI based on EKG changes of anterior and lateral ST segment elevation not present in baseline studies on file with his PCP. After receiving appropriate pre-hospital interventions, including aspirin 325 mg, and supplemental oxygen 4L by nasal cannula, he was further evaluated in the Emergency Room, where his diagnosis was confirmed, he received clopidogrel 600mg, and he was prepared for PCI. His door-to-balloon time within the hospital was 53 minutes.

2. Coronary Artery Disease, status post Drug-eluting Stent Placement  
   As above. Everolimus eluting stents, serial numbers ## and ## were placed at the left main coronary artery and the left circumflex coronary artery, respectively. He will require oral dual-antiplatelet therapy with clopidogrel and aspirin for at least 12 months after stent placement, and may benefit from a longer duration potentially. Dual antiplatelet therapy should not be stopped except emergently, e.g. in the setting of uncontrolled bleeding, without consultation with Interventional Cardiology. He may be a candidate for elective coronary artery bypass grafting if his cardiac disease continues to progress.

3. Acute Congestive Heart Failure, systolic, ejection fraction 35-45%  
   This is a previously unrecognized finding, likely new or significantly worsened in the setting of acute myocardial infarction. He was monitored on continuous cardiac telemetry, and no new arrhythmias were identified in the 72 hours post-PCI. He was discharged on low dose spironolactone, in the setting of multi-vessel disease, diabetes and with impaired left ventricular systolic function. Due to intolerance of ACE inhibitors noted in his primary care records, he was discharged instead on an angiotensin receptor blocker. He will require careful medication management and close monitoring of his weight, cardiac symptoms, renal function and serum electrolytes. He exhibits mild symptoms with exertion, albeit in the immediate post-MI setting, and has evidence of moderate functional impairment on echocardiogram. He will be reevaluated every 3-6 months for arrhythmias and declining cardiac function. He may benefit from implanted cardiac defibrillator placement if these features develop in the future.

4. Ischemic Cardiomyopathy, New  
   As above.

5. Hyperlipidemia, Mixed, Chronic  
   Lipid panel on admission showed Total Cholesterol 250 , LDL 150, HDL 56, Triglycerides 220. Accordingly, pravastatin was replaced with higher potency atorvastatin. 

6. Hypertension, Chronic  
   Patient’s home medication hydrochlorothiazide was held due to contrast dye exposure and relative hypotension after initiation of agents specifically indicated in the setting of myocardial infarction and congestive heart failure.

7. Lung Nodule, Left Lower Lobe, New  
   This is a new finding, specifically a 2 cm nodule with [mostly benign features] located in the superior segment of the left lower lobe. This should be confirmed and followed by interval imaging outside the setting of acute congestive heart failure, within 4-6 weeks of discharge.

8. Diabetes, Chronic  
   Most recent Hgb A1c was 8.3 two months prior to admission. Metformin was held on admission, due to contrast dye exposure during PCI. Patient was placed on an 1800 kcal diet and hyperglycemia monitoring protocol and covered with sliding scale insulin as needed. Recommend restarting metformin at 1000 mg twice daily if renal function remains stable 1-2 weeks after discharge. An A1c was rechecked prior to discharge, which remains pending at this time.

9. Tobacco Use Disorder, Chronic  
   The patient in the preparation stage of quitting. He rates his motivation to quit as 8/10, driven by his concern for his cardiac health and his desire to see his grandchildren grow up. He rates his self-efficacy as 6/10. He declined a tobacco replacement prescription, preferring to quit “cold turkey”. He was referred to a local smoking cessation support group near his home. 

#####Allergies: 
* Lisinopril causes cough 
* Lactose-intolerant
* NSAIDs avoid for 6 months after acute myocardial infarction

#####Medications on Admission:
* pravastatin 20 mg by mouth once daily in the evening
* losartan/HCTZ 50/12.5 mg by mouth once daily in the morning
* metformin 500 mg by mouth once daily in the morning

#####Medications at Discharge: 
* atorvastatin 40 mg by mouth once daily in the evening
* losartan 50 mg by mouth once daily in the morning
* metoprolol tartrate 100 mg by mouth twice daily, in the morning and evening
* spironolactone 12.5 mg by mouth once daily in the morning
* furosemide 40 mg by mouth twice daily, at 8am and 1pm
* aspirin enteric-coated 81 mg by mouth once daily
* clopidogrel 75 mg by mouth once daily
* potassium chloride 20 meq by mouth once daily

#####Pending laboratory or other studies: 
* 2cm lung nodule, Left Lower Lobe, noted incidentally on PA/Lat Chest X-ray, needs follow up PA/Lat Chest X-ray in 4-6 weeks after discharge
* Hemoglobin A1c was ordered and pending at discharge

**Disposition:** Nursing Home

#####Status at Discharge: 
* Condition improved from admission
* NYHA Class II, AHA Stage C heart failure
* Meets ADLs and IADLs independently  although may require assistance with new medication regimen
* Discharge weight: 235 lb

**Code Status:** Full Code

#####Rehabilitation/Home Health Orders: 
* Assess functional status and safety in the home
* Medication teaching
* Disease management for CHF, including diet and weight monitoring
* Wound care
* Notify physician immediately for weight gain greater than 2 pounds in 24 hours or 5 pounds in a week via home telemonitoring scale
* Monitor serum electrolytes and serum creatinine bi-weekly 

**Diet:** Low-salt, low-cholesterol, 1800 kcal/day diabetic weight reducing, high fiber, lactose-free

**Activity level:** Avoid strenuous activity or lifting more than 10 pounds until otherwise instructed

#####Discharge Instructions:
* Smoking cessation
* Keep all scheduled appointments
* Monitor daily weights

#####Follow-up Appointments: 
* Dr. John Hale, Primary Care Physician, within 3 days of nursing home discharge
* Dr. Ann Putnam, Cardiology, within 1 month of hospital discharge
* Smoking Cessation Support Group

**Next-of-Kin/Caregiver/Surrogate decision maker:** Elizabeth Proctor, wife, phone 978-744-1692

**Dictated by:** Dr. Mary Warren

**Cosigner:** Dr. Abigail Williams

**CC:** 
* Dr. John Hale
* Dr. Tom Danforth
* Dr. Ann Putnam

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
