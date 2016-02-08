### Roles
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
