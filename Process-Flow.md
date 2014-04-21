##### 1. New request
  - enters description, location. Optionally, amount, photographs

##### 2. OCD selects assessing agency

---

###### In parallel:

##### 3. OCD (validation)

##### 4. Agency (domain-specific validation and assessment)

---

##### 5. OCD selects tentative implementing agency
  - implementing agency simply sets permission for whatever agency is allowed to modify the request. that is, if at first the DPWH is set as the implementing agency and the DBM decides to change it to DILG, the implementing agency is set to DILG, and the DILG gets the permissions, while the DPWH permissions get revoked.

##### 6. OCD does validation, sets isValid (i.e. did this really happen), which specifies whether or not this project should be done

```
if(assessingAgency == thisAgency){
	Agency marks validation
	Agency uploads: requirements (e.g. BP 202 and Program of Works)
	Agency fills in: costing
	Agency signs off
}
```

##### 7. OCD reviews the existing document then signs off on it

##### 8. OP may revise fields

##### 9. OP marks proposal as approved for sending to DBM

##### 10. DBM finalizes implementing agency

##### 11. DBM generates SARO

##### 12. DBM connects SARO to proposal in ticketing system
  - possibly by referencing OpenRecon proposal ID in eBudget