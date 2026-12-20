# Fictional correspondence archive

This is a reading copy of all 25 fictional records. Each record keeps its original split and provenance. Family IDs document how related scenarios were grouped for this experiment. All records are synthetic and have `human_reviewed: false`. The learning commands take the separate JSONL fixtures as inputs.

## Independent teaching fixture

### fixture-001

Renewal request for a hot-work permit at the fictional Alder Pump Station

- Split: `train`
- Group: `alder-permit`
- Family: `permit-renewal`
- Source: Fictional teaching example authored in this Codex session
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Permit Officer,
Please renew the hot-work permit for the pump room at Alder Pump Station. The fire watch will remain on duty until the area is checked at the end of the shift.
Regards, Site Supervisor
```

### fixture-002

Survey datum confirmation for the fictional Larch Canal Crossing

- Split: `train`
- Group: `larch-datum`
- Family: `survey-datum`
- Source: Fictional teaching example authored in this Codex session
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Survey Team,
The reference level for the Larch Canal Crossing is the brass mark beside the west abutment. Please record this datum in your field book before setting out the parapet.
Regards, Resident Engineer
```

### fixture-003

Silt discharge exceedance notification for the fictional Fern Basin project

- Split: `train`
- Group: `fern-discharge`
- Family: `environmental-exceedance`
- Source: Fictional teaching example authored in this Codex session
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Environmental Officer,
The Fern Basin discharge exceeded the site turbidity limit this morning. The crew stopped pumping and collected a second sample. We will record the reading in the environmental log.
Regards, Site Agent
```

### fixture-004

Acknowledgement of a neighbour’s noise complaint at the fictional Juniper Hall project

- Split: `validation`
- Group: `juniper-noise`
- Family: `community-complaint`
- Source: Fictional teaching example authored in this Codex session
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Resident,
Thank you for reporting the early-morning noise at Juniper Hall. We have logged your complaint and asked the site team to check the start times of plant operations.
Regards, Community Liaison
```

### fixture-005

Verification of a completed defect repair at the fictional Willow Library project

- Split: `validation`
- Group: `willow-defect`
- Family: `defect-closeout`
- Source: Fictional teaching example authored in this Codex session
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Contractor,
The loose handrail reported at Willow Library has been repaired. We inspected the fixing today and closed item 42 on the defects register.
Regards, Clerk of Works
```

### fixture-006

Handover of physical keys for the fictional Beech Theatre project

- Split: `test`
- Group: `beech-keys`
- Family: `handover-keys`
- Source: Fictional teaching example authored in this Codex session
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Facilities Manager,
The keys for the Beech Theatre plant rooms are in the signed handover pouch. Please check the tags against the key register and advise if a spare is missing.
Regards, Handover Coordinator
```

### fixture-007

Warranty registration confirmation for the fictional Aspen Pavilion lift

- Split: `test`
- Group: `aspen-warranty`
- Family: `warranty-registration`
- Source: Fictional teaching example authored in this Codex session
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Building Manager,
We have registered the lift warranty for Aspen Pavilion. Please retain confirmation № 73 with the service booklet and quote it when contacting the supplier.
Regards, Handover Team
```

## Supplied opt-in training transcripts

### deepseek-001

Document transmittal for a fictional harbour walkway project, contractor to engineer

- Split: `train`
- Group: `deepseek-group-transmittal`
- Family: `document-transmittal`
- Source: DeepSeek chat; exact model version unspecified
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Engineer, Please find attached the updated temporary works drawing package for the Harbour Walkway project. This transmittal covers drawing sheets A-101 to A-108 and the supporting calculation summary. The package is issued for your review and comment. Please confirm receipt and advise whether any further information is required. Regards, Contractor's Document Controller, Meridian Harbour Walkway Project.
```

### deepseek-002

Temporary works review request for a fictional pedestrian bridge refurbishment, contractor to engineer

- Split: `train`
- Group: `deepseek-group-tempworks`
- Family: `technical-submittal-review`
- Source: DeepSeek chat; exact model version unspecified
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Engineer, We request your review of the temporary propping arrangement proposed for the Old Mill Footbridge refurbishment. The submission includes the propping layout, load summary and inspection schedule. The works are planned to commence next month. Please provide your comments within the agreed review period so the programme can be maintained. Regards, Contractor's Temporary Works Coordinator, Old Mill Footbridge Project.
```

### deepseek-003

Site instruction acknowledgement for a fictional school extension project, contractor to engineer

- Split: `train`
- Group: `deepseek-group-siteinstruction`
- Family: `instruction-and-change`
- Source: DeepSeek chat; exact model version unspecified
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Engineer, We acknowledge receipt of Site Instruction 14 concerning the relocation of the site access gate at the Northfield School Extension. Our site team has recorded the instruction and will proceed as directed. We will confirm the revised access arrangement once the gate position is marked on site. Regards, Contractor's Site Manager, Northfield School Extension Project.
```

### deepseek-004

Quality test coordination for a fictional water treatment upgrade, employer to contractor

- Split: `train`
- Group: `deepseek-group-qualitytest`
- Family: `inspection-and-testing`
- Source: DeepSeek chat; exact model version unspecified
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Contractor, We write to coordinate the concrete cube testing for the Riverside Water Treatment Upgrade. Please confirm the proposed test dates, the sampling locations and the independent testing laboratory attending. We ask that results be shared with the Employer's Representative within two working days of each test. Regards, Employer's Quality Representative, Riverside Water Treatment Upgrade.
```

### deepseek-005

Schedule update request for a fictional warehouse fit-out, engineer to contractor

- Split: `train`
- Group: `deepseek-group-scheduleupdate`
- Family: `programme-and-progress`
- Source: DeepSeek chat; exact model version unspecified
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Contractor, Please provide an updated schedule for the Eastgate Warehouse Fit-Out reflecting the current progress on site. The update should show completed activities, remaining works and any changes to the planned sequence. Kindly submit the revised schedule by the end of the week so we can review it at the next progress meeting. Regards, Engineer's Project Manager, Eastgate Warehouse Fit-Out.
```

### deepseek-006

Response asking for particulars of a delay event on a fictional depot redevelopment, employer to contractor

- Split: `train`
- Group: `deepseek-group-delayparticulars`
- Family: `submission-particulars`
- Source: DeepSeek chat; exact model version unspecified
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Contractor, We refer to your recent notice of a delay event affecting the Calder Depot Redevelopment. Please provide particulars of the event, including the date it occurred, the activities affected and the records supporting your account. We will review the information once received and respond in due course. Regards, Employer's Contracts Representative, Calder Depot Redevelopment.
```

### syn_001

site access delay

- Split: `train`
- Group: `grp_access_delay`
- Family: `delay-and-disruption`
- Source: Qwen3.7-Plus via Qwen chat
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Engineer, we report that site access remains restricted due to unresolved utility conflicts in the northern sector. Our mobilized crew cannot commence excavation as scheduled. We request immediate coordination with the local authority to clear the obstruction. Please advise on the expected resolution timeline so we may adjust our resource allocation accordingly. Regards, Contractor.
```

### syn_002

drawing clarification

- Split: `train`
- Group: `grp_drawing_clarification`
- Family: `technical-submittal-review`
- Source: Qwen3.7-Plus via Qwen chat
- Synthetic: `true`
- Human reviewed: `false`

```text
To the Engineering Team, reference is made to structural detail sheet four regarding beam connections. The specified bolt diameter conflicts with the available flange width shown in the architectural plans. Please clarify which dimension takes precedence or provide revised details. We have paused fabrication for this section pending your instruction to ensure compliance with design intent. Sincerely, Contractor.
```

### syn_003

delivery notice

- Split: `train`
- Group: `grp_delivery_notice`
- Family: `delivery-logistics`
- Source: Qwen3.7-Plus via Qwen chat
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Employer, please be advised that the prefabricated steel modules are scheduled for delivery next Tuesday morning. We require confirmation that the laydown area is prepared and accessible for heavy lifting equipment. Failure to provide adequate space may result in off-site storage costs. Kindly confirm readiness by end of day Friday to avoid logistical delays. Best regards, Contractor.
```

### syn_004

progress update

- Split: `train`
- Group: `grp_progress_update`
- Family: `programme-and-progress`
- Source: Qwen3.7-Plus via Qwen chat
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Engineer, this letter serves as our monthly progress report. Foundation works are ninety percent complete, ahead of the baseline schedule. However, minor weather delays affected exterior cladding installation last week. We have implemented overtime shifts to recover the lost time. Attached is the updated look-ahead schedule for your review. We anticipate meeting the next milestone date. Regards, Contractor.
```

### syn_005

change evaluation request

- Split: `train`
- Group: `grp_change_eval`
- Family: `instruction-and-change`
- Source: Qwen3.7-Plus via Qwen chat
- Synthetic: `true`
- Human reviewed: `false`

```text
To the Project Manager, we refer to the verbal instruction received yesterday regarding the additional landscaping requirements. Please issue a formal variation order so we may evaluate the impact on cost and program. Without written authorization, we cannot procure the necessary materials or allocate labor. We await your formal instruction to proceed with these extra works efficiently. Sincerely, Contractor.
```

### syn_006

response requesting supporting records

- Split: `train`
- Group: `grp_supporting_records`
- Family: `submission-particulars`
- Source: Qwen3.7-Plus via Qwen chat
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Contractor, we acknowledge receipt of your claim regarding extended site overheads. To facilitate our assessment, please provide daily site diaries, personnel attendance records, and equipment logs for the period in question. These documents are necessary to verify the actual resources deployed during the alleged delay. Submit these records within seven days for our review. Regards, Engineer.
```

### grok-001

Inspection coordination for foundation works at Riverside Access Road project

- Split: `train`
- Group: `grok-insp-coord-01`
- Family: `inspection-and-testing`
- Source: Grok via grok.com, Fast mode; exact model version unspecified
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Engineer,

We confirm readiness for the scheduled inspection of foundation pour areas on Section B tomorrow at 09:00. Temporary access platforms and lighting have been arranged. Please advise if any additional documentation or safety briefings are required before the visit. Our site supervisor will be available throughout.

Regards,
Contractor’s Representative
```

### grok-002

Material substitution request for aggregate supply on Highland Bridge widening

- Split: `train`
- Group: `grok-mat-sub-02`
- Family: `technical-submittal-review`
- Source: Grok via grok.com, Fast mode; exact model version unspecified
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Employer,

Owing to delayed delivery from the approved quarry, we propose substituting the specified coarse aggregate with an equivalent grade from an alternative source. Laboratory certificates confirming compliance with the project specification are attached for review. We request confirmation of acceptability before proceeding with the next pour.

Yours faithfully,
Contractor’s Project Manager
```

### grok-003

Meeting follow-up after progress review on Coastal Embankment works

- Split: `train`
- Group: `grok-meet-fu-03`
- Family: `programme-and-progress`
- Source: Grok via grok.com, Fast mode; exact model version unspecified
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Contractor,

Thank you for attending yesterday’s progress meeting. As discussed, please submit the updated programme reflecting the revised earthworks sequence by Friday. The Engineer’s team will review the temporary works proposals for the next stage once received. Minutes of the meeting will follow separately.

Kind regards,
Engineer’s Representative
```

### grok-004

Weather records notice for rainfall events at Valley Junction interchange

- Split: `train`
- Group: `grok-weather-04`
- Family: `delay-and-disruption`
- Source: Grok via grok.com, Fast mode; exact model version unspecified
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Engineer,

Please find attached daily weather records for the period 1 to 15 of this month, including rainfall totals measured on site. Continuous precipitation on three consecutive days limited outdoor activities. These records are provided for information and site diary completeness.

Yours sincerely,
Contractor’s Site Agent
```

### grok-005

Revised work sequence notification for structural steel erection on City Plaza development

- Split: `train`
- Group: `grok-seq-rev-05`
- Family: `programme-and-progress`
- Source: Grok via grok.com, Fast mode; exact model version unspecified
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Contractor,

Following coordination with adjacent trade contractors, the sequence for structural steel erection on Level 3 has been adjusted. Work is now scheduled to commence two days later than previously indicated. Please update your method statements accordingly and confirm resource availability.

Best regards,
Employer’s Project Coordinator
```

### grok-006

Response seeking clarification of a cost submission for temporary fencing on Northern Link road

- Split: `train`
- Group: `grok-cost-clar-06`
- Family: `submission-particulars`
- Source: Grok via grok.com, Fast mode; exact model version unspecified
- Synthetic: `true`
- Human reviewed: `false`

```text
Dear Contractor,

We have received your recent cost submission relating to temporary fencing works. To assist our review, please clarify the quantities applied to the perimeter sections and provide a breakdown of the unit rates used. Supporting measurements would be helpful. We look forward to your reply.

Yours faithfully,
Engineer’s Cost Manager
```
