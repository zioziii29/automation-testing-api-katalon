# automation-testing-api-katalon
Automation Testing API Katalon CRUD

🛠 Tech Stack
- Katalon Studio Enterprise 10.4.3
- Groovy
- REST API
- MockAPI

🌐 API

Base URL:
https://68ecb27deff9ad3b1402e423.mockapi.io/api/crm

Resource:
/users

📁 Test Coverage
CRUD Scenario :
✅ Create User
✅ Get User By ID
✅ Update User
✅ Delete User
✅ Negative Test: Get User After Delete (404)

🧪 Test Cases
Test Case	                              Description
1. TC_CreateUser                        Create user & save userId
2. TC_GetUserById                       Get user by ID
3. TC_UpdateUser                        Update user data
4. TC_DeleteUser                        Delete user
5. TC_Negative_GetUserAfterDelete       Verify user not found

🧩 Test Suite
1. TS_User_CRUD

🔑 Global Variables
Variable	                Description
1. baseUrl	              API base URL
2. userId	                User ID from Create User

🚀 Execution Flow:
Create User -> Get User By ID -> Update User -> Delete User -> Negative Validation

📌 Notes
API menggunakan MockAPI (dummy data)

👤 Author
Muhamad Syahrozi
QA / API Automation Engineer
