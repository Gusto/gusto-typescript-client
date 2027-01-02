## Typescript SDK Changes:
* `gustoembedded.contractorPaymentGroups.get()`:  `response.contractorPayments[].contractorUuid` **Changed** (Breaking ⚠️)
* `gustoembedded.contractorPayments.getReceipt()`: `response.contractorPayments[]` **Changed** (Breaking ⚠️)
    - `contractorType` **Changed** (Breaking ⚠️)
    - `contractorUuid` **Changed** (Breaking ⚠️)
* `gustoembedded.historicalEmployees.update()`:  `response.jobs[].compensations[].title` **Changed** (Breaking ⚠️)
* `gustoembedded.employees.createHistorical()`:  `response.jobs[].compensations[].title` **Changed** (Breaking ⚠️)
* `gustoembedded.jobsAndCompensations.getCompensations()`:  `response.[].title` **Changed** (Breaking ⚠️)
* `gustoembedded.jobsAndCompensations.createCompensation()`:  `response.title` **Changed** (Breaking ⚠️)
* `gustoembedded.jobsAndCompensations.getCompensation()`:  `response.title` **Changed** (Breaking ⚠️)
* `gustoembedded.jobsAndCompensations.updateCompensation()`:  `response.title` **Changed** (Breaking ⚠️)
* `gustoembedded.jobsAndCompensations.getJob()`:  `response.compensations[].title` **Changed** (Breaking ⚠️)
* `gustoembedded.jobsAndCompensations.update()`:  `response.compensations[].title` **Changed** (Breaking ⚠️)
* `gustoembedded.jobsAndCompensations.getJobs()`:  `response.[].compensations[].title` **Changed** (Breaking ⚠️)
* `gustoembedded.jobsAndCompensations.createJob()`: 
  * `request.jobsCreateRequestBody` **Changed** (Breaking ⚠️)
    - `title` **Changed**
    - `treasuryTippedOccupationCodes` **Removed** (Breaking ⚠️)
  *  `response.compensations[].title` **Changed** (Breaking ⚠️)
* `gustoembedded.contractorPaymentGroups.fund()`:  `response.contractorPayments[].contractorUuid` **Changed** (Breaking ⚠️)
* `gustoembedded.contractorPaymentGroups.create()`:  `response.contractorPayments[].contractorUuid` **Changed** (Breaking ⚠️)
* `gustoembedded.employees.create()`:  `response.jobs[].compensations[].title` **Changed** (Breaking ⚠️)
* `gustoembedded.contractorPayments.list()`: `response` **Changed** (Breaking ⚠️)
    - `union(Contractor-Payment-Summary).contractorPayments[].payments[].contractorUuid` **Changed** (Breaking ⚠️)
    - `union(Contractor-Payment-Summary-By-Dates).contractorPayments[].contractorUuid` **Changed** (Breaking ⚠️)
* `gustoembedded.employees.list()`: 
  *  `request.flsaStatus` **Added**
  *  `response.[].jobs[].compensations[].title` **Changed** (Breaking ⚠️)
* `gustoembedded.contractorPayments.create()`:  `response.contractorUuid` **Changed** (Breaking ⚠️)
* `gustoembedded.contractorPayments.get()`:  `response.contractorUuid` **Changed** (Breaking ⚠️)
* `gustoembedded.contractorPaymentGroups.postV1ContractorPaymentGroupsContractorPaymentGroupUuidGeneratedDocumentsPrintableContractorPaymentChecks()`:  `response.contractorCheckNumberMapping[].contractorUuid` **Changed** (Breaking ⚠️)
* `gustoembedded.contractorPayments.fund()`:  `response.contractorUuid` **Changed** (Breaking ⚠️)
* `gustoembedded.employees.get()`:  `response.jobs[].compensations[].title` **Changed** (Breaking ⚠️)
* `gustoembedded.employees.update()`:  `response.jobs[].compensations[].title` **Changed** (Breaking ⚠️)
* `gustoembedded.achTransactions.getAll()`:  `response.[].achTraceIdentifier` **Added**
* `gustoembedded.industrySelection.update()`:  `error.status[503]` **Added**
* `gustoembedded.federalTaxDetails.update()`: 
  *  `request.federalTaxDetailsUpdate.ssaEmployerPin` **Added**
  * `response` **Changed**
    - `hasSsaEmployerPin` **Added**
    - `ssaEmployerPinCollectable` **Added**
* `gustoembedded.federalTaxDetails.get()`: `response` **Changed**
    - `hasSsaEmployerPin` **Added**
    - `ssaEmployerPinCollectable` **Added**
* `gustoembedded.peopleBatches.postV1CompaniesCompanyIdPeopleBatches()`: 
  *  `request.requestBody.batch[].job.title` **Changed**
* `gustoembedded.timeOffRequests.postV1CompaniesCompanyUuidTimeOffRequestsPreview()`:  `response.negativeBalanceLimitHours` **Added**
