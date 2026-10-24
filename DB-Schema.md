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

## Conversation Table

consersation_id PK |
conversation_type ENUM(DIRECT , GROUP) |
group_id FK nullable
created_by FK |
created_at |
updated_at 

## Conversation_Participants Table

conversation_participants_id PK | 
conversation_id FK | 
user_id FK |
created_at |
updated_at

## Message Table

message_id PK |
conversation_id FK |
sender_id FK |
content |
created_at |
updated_at


