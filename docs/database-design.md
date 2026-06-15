User
Lead
Task
Activity


users
-----
id
first_name
last_name
email
phone
password
role
profile_image
is_active
last_login
created_at
updated_at



Role
--------------
admin
manager
executive


leads
-----
id
first_name
last_name
email
phone
company_name
designation
website
budget
source
status
assigned_to
description
created_by
created_at
updated_at


Lead Source:
-----
website
facebook
linkedin
instagram
google
referral
email
other



Lead Status:
new
contacted
qualified
proposal_sent
negotiation
won
lost




Tasks Table
tasks
-----
id
lead_id
title
description
assigned_to
due_date
status
priority
created_by
created_at
updated_at


Status
pending
in_progress
completed
cancelled

Priority
low
medium
high
urgent








Activities Table
activities
-----
id
lead_id
activity_type
description
created_by
created_at



Activity Type
call
email
meeting
whatsapp
demo
note



Relationships
User
 |
 ├── Lead (created_by)
 ├── Lead (assigned_to)
 ├── Task (assigned_to)
 └── Activity (created_by)

Lead
 |
 ├── Task
 └── Activity









Django Models ki Planning
User
├── has many Leads (created_by)
├── has many Leads (assigned_to)
├── has many Tasks
└── has many Activities



Lead
├── belongs to User (created_by)
├── belongs to User (assigned_to)
├── has many Tasks
└── has many Activities



Task
├── belongs to Lead
└── belongs to User




Activity
├── belongs to Lead
└── belongs to User