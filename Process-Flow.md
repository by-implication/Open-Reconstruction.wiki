/////////////////////
Entity makes new request
/////////////////////
LGU/GOCC/NGA makes a new request
LGU enters: description, location. Optionally, amount, photographs
LGU sends

OCD selects assessing agency (currently only DPWH, but will extend to other agencies once they’re ready)

/////////////////////
In parallel: 
- OCD (validation) 
- Agency (domain-specific validation and assessment)
/////////////////////

OCD selects tentative implementing agency

// implementing agency simply sets permission for whatever agency is allowed to modify the request. that is, if at first the DPWH is set as the implementing agency and the DBM decides to change it to DILG, the implementing agency is set to DILG, and the DILG gets the permissions, while the DPWH permissions get revoked.

OCD does validation, sets isValid (i.e. did this really happen), which specifies whether or not this project should be done

if(assessingAgency == thisAgency){
	Agency marks validation
	Agency uploads: requirements (e.g. BP 202 and Program of Works)
Agency fills in: costing
Agency signs off
}

/////////////////////
OCD
/////////////////////

OCD reviews the existing document then signs off on it

/////////////////////
OP
/////////////////////

OP may revise fields
OP marks proposal as approved for sending to DBM

/////////////////////
DBM
/////////////////////



DBM finalizes implementing agency
DBM generates SARO
DBM connects SARO to proposal in ticketing system
  // possibly by referencing OpenRecon proposal ID in eBudget
