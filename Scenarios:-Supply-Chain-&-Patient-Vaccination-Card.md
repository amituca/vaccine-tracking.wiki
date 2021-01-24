The following scenarios are considered for the MVP:

# 1. Supply Chain view
In this scenario the vaccine manufacturers will be allowed to register a new vaccine lot. Each manufacturer will receive a unique blockchain identity with which he will authenticate himself and register the new lot together with the storage conditions. Shipping companies will be allowed to register a new shipment and update the status of this shipment as it is moved from one location to another. Hooks from the ERP system can automatically push data to the blockchain and update the shipment status.
The purpose of this scenario is within a single query over the vaccine lot, shipment ID, or manufacturing ID to retrieve the overview of the entire supply chain for a particular vaccine lot. 
A semaphore (red, orange, green) like indicator will display if the storage conditions indicated by the manufacturer were fulfilled at all times.

Relevant end-points which will trigger one transaction each on the blockchain:

`/createVaccine(manufacturer, mfg_date, location, date, units, storage_conditions, status) -> returns a lot_ID`

`/updateVaccineLocation(lot_ID, new_location) -> returns OK/NOK`

`/updateVaccineTemperature(lot_ID, new_storage_conditions) -> returns OK/NOK`

`/updateVaccineStatus(lot_D, new_status) -> returns OK/NOK`

`/queryVaccine(lot_ID) -> returns all the relevant transactions for that particular lot_ID`

# 2. Patient immunization certificate
Once the patient receive an inoculation he can register this action anonymously on the blockchain. From the vaccination unit he will receive the unique identifier of the lot of which he was vaccinated. With this information only he can register in the database and receive a digital certificate. 

Later on, as well with a unique authorization from a medical unit, the patient will be able to register observed side effects. The result should be a global database of the vaccination process.

Relevant end-points which will trigger one transaction each on the blockchain:

`/createVaccine(manufacturer, mfg_date, location, date, units, storage_conditions, status) -> returns a lot_ID` This step is required in the case that the vaccine has not already been registered in the system by the manufacturer.

`/newInoculation(lot_ID, inoculation_date, inoculation_center, medical_authorization_id) -> returns certificate information`

`/queryVaccine(lot_ID) -> returns all the relevant transactions for that particular lot_ID -> returns OK/NOK`