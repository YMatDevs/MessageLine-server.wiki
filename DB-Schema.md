## [DB diagram url](https://dbdesigner.page.link/VtHNST7XxxyoXtg27)

## USER Table

user_id PK |
name |
email |
password_hash |
avatar_url |
created_at |
updated_at

## Pending Registration Table

id |
name |
email |
password_hash |
otp_hash |
otp_expires_at |
otp_attempts |
otp_verifies_at |
registration_expires_at |
created_at |
updated_at


## GROUP Table

group_id PK |
created_by FK |
name |
description |
created_at |
updated_at

## GROUP_MEMBERS Table

group_member_id PK | 
group_id FK | 
user_id FK |
Role 

