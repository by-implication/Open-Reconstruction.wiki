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



REQUEST STATES:
CREATED
SIGNOFF:level (level = how many have signed off on this)
FUNDED (assigned to a SARO by DBM)
REJECTED (by any authorized account)

ACTIONS:
ASSESSMENT
completion of all information required for implementing agency to implement. more often than not, implementing agency is identical to assessing agency.
VALIDATION
check whether shit is true or false
SIGNOFF
the declaration that the entity performing this action considers the request in its current form suited for implementation, ready for review for the next entity.
Request is only submitted to DBM when OCD, AGENCY, and OP have all signed off.
an entity can retract its signoff any time before saro has been issued, and it will also retract all other signoffs done after it. The system will require a remark for the retraction, and notifies all parties whose signoffs have been automatically retracted of the reason that the retractor specified in its remark.
Think of this as “ready” for TF2.
FUND
assign a SARO to a particular request
COMMENT

ACCOUNT TYPES:
REQUESTER [LGU|GOCC|NGA] 
creates requests
OCD
ASSIGNS assessing agencies
VALIDATION
SIGNOFF
ASSESSING AGENCY [DPWH|...]
ASSESSMENT
VALIDATION
SIGNOFF
OP
SIGNOFF
DBM
FUND
