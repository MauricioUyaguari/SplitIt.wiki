Schema

# User Model

| Column Name  | Data Type | Details |
| ------------- | ------------- | ------------- | 
| Email  | String  | Required |
| Image_url  | string | required; but defaulted  |
|password_digest | string | required |
| session_token | string | required |


# Friend Model 

| Column Name  | Data Type | Details |
| ------------- | ------------- | ------------- | 
| user_id  | integer | Required |
| friend_id  | integer | required  |


# Bill Model

| Column Name  | Data Type | Details |
| ------------- | ------------- | ------------- | 
| Title  | String  | Required |
| Description  | string | optional  |
| Date | Date | required but defaulted to today |
| payer_id | integer | required |
| Total_Amt | Float | required |



# Split Model 
| Column Name  | Data Type | Details |
| ------------- | ------------- | ------------- | 
| User_Id  | Integer  | Required |
| Bill_Id  | Integer  | Required |
| Amount_Due  | Float  | Required |

# Transaction Model 

| Column Name  | Data Type | Details |
| ------------- | ------------- | ------------- | 
| Payer_Id  | Integer  | Required |
| receiver_id | Integer  | Required |
| Amount_Payed  | Float  | Required |
| Date | Date | Required but defaulted to today |


# Comment Model

| Column Name  | Data Type | Details |
| ------------- | ------------- | ------------- | 
| Body  | Text  | Required |
| Author_Id  | Integer  | Required |
| Bill_Id  | Integer  | Required |