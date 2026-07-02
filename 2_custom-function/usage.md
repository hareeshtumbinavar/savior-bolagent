# Custom Function Usage

# Configuration
Before testing, replace:
https://YOUR_NGROK_URL/api/emergency
with your current ngrok URL or your production backend URL.S

## Function Name
`post_api_emergency`

## Purpose
This function sends the collected emergency information from the Bolna AI agent to the FastAPI backend.

## Trigger
The AI calls this function after collecting all the required emergency information from the caller.

## Method
POST

## Endpoint
Configured in the Bolna Custom Function.

## Request Body
The function sends the collected emergency information as a JSON object.

Fields include:

- caller_name
- caller_phone
- victim_name
- emergency_type
- severity
- location
- landmark
- victims
- description
- immediate_danger
- summary

## Expected Response
A successful response confirms that the backend has received and processed the emergency information.
