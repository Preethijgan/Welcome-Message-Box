## Aim:
To get a user’s name as input and display a personalized welcome message using a Switch Case activity in UiPath. If the name is "RAM", display "Welcome Mr. Ramachandran"; otherwise, display "Welcome <Given Name>". Different messages can be added for other specific names using the Switch Case.

## Procedure:
### STEP 1: 
Open UiPath Studio and create a new Sequence.
### Step 2: 
Use an Input Dialog Activity:
- Title: Enter Name
- Label: Please enter your name
### STEP 3: 
Add a Switch Activity:
- TypeArgument: String
- Define Cases in Switch:
- Case "RAM" → Use a Message Box Activity: "Welcome Mr. Ramachandran"
- Default Case → Message Box: "Welcome " + userName
### STEP 4:
Run the Workflow and test with different names to see the corresponding messages.

## Output:
<img width="1912" height="1071" alt="Screenshot 2025-08-22 210814" src="https://github.com/user-attachments/assets/d71b5c8d-61f4-4532-b556-ac740733dc9d" />
<img width="1919" height="1078" alt="Screenshot 2025-08-22 210841" src="https://github.com/user-attachments/assets/73c04f54-b8c2-4c27-90fa-9158d544b666" />
<img width="1917" height="1072" alt="Screenshot 2025-08-22 211029" src="https://github.com/user-attachments/assets/0d09a63f-521d-43e5-b34d-895b650f2b06" />
<img width="1919" height="1078" alt="Screenshot 2025-08-22 210935" src="https://github.com/user-attachments/assets/6316d14c-a7e8-4672-9554-e8ff83d80730" />



# Result:
The UiPath workflow successfully demonstrates how to take user input and display a personalized message using the Switch Case activity.
