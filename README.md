# Face Recognition-Based Attendance Management System

An intelligent attendance system that captures classroom images at hourly intervals, recognizes student faces using **AWS Rekognition Custom Labels**, and automatically updates attendance records — all visualized on a simple web dashboard.

---

## Overview

A camera captures a photo every hour. The image is sent to a trained Rekognition Custom Labels model, which identifies the students present. Recognized images are archived in **Amazon S3**, and each recognized student's attendance count is updated in **DynamoDB** via a Lambda function. A lightweight HTML/JS dashboard fetches and displays the live attendance data through **API Gateway**.

---

## Architecture

```mermaid
flowchart TD
    CAM[Camera] -->|Captures image hourly| IMG[Captured Image]
    IMG --> S3[(Amazon S3<br/>Image Archive)]
    IMG --> REK[AWS Rekognition<br/>Custom Labels Model]
    REK -->|Recognized student name| ATTAPI[API Gateway<br/>Attend Endpoint]
    ATTAPI --> ATTLAMBDA[Lambda<br/>AttendFunction]
    ATTLAMBDA --> DDB[(DynamoDB<br/>Attendance Table)]

    WEB[Web Dashboard] --> FETCHAPI[API Gateway<br/>Fetch Endpoint]
    FETCHAPI --> FETCHLAMBDA[Lambda<br/>FetchFunction]
    FETCHLAMBDA --> DDB
```

**Flow:**
1. `main.py` / `attendance.py` captures an image from the camera every hour.
2. The image is uploaded to an S3 bucket for record-keeping.
3. The image is sent to a Rekognition Custom Labels model trained to recognize each student's face.
4. If a match is found, a GET request hits the **Attend** API Gateway endpoint, which triggers a Lambda function to increment that student's attendance count in DynamoDB.
5. The web dashboard calls the **Fetch** API Gateway endpoint on load, which triggers a Lambda function that scans DynamoDB and returns all attendance records as JSON.
6. `script.js` renders the returned data into an HTML table.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Face Recognition | AWS Rekognition (Custom Labels) |
| Image Capture | Python, OpenCV |
| Image Storage | Amazon S3 |
| Database | Amazon DynamoDB |
| Backend Logic | AWS Lambda (Python) |
| API Layer | Amazon API Gateway |
| Frontend | HTML, CSS, JavaScript |

---

## Prerequisites

- AWS account with access to S3, Rekognition, DynamoDB, Lambda, and API Gateway
- Python 3.x with `boto3`, `opencv-python`, and `requests` installed
- A camera (webcam) connected to the capture device
- 50–60 training images per person, covering **at least 5 people** (Rekognition requires a minimum label diversity to train successfully)

---

## Setup

### 1. Build the training dataset & train the model
1. Capture 50–60 face images per person locally.
2. Create an S3 bucket in your target AWS region and upload the image folders.
3. In AWS Rekognition → **Custom Labels** → **Get Started**, create the dedicated console S3 bucket if prompted.
4. Create a new **Project**, then **Create Dataset** → **Import images from S3**, pointing to your bucket. Enable **Automatic labelling**.
5. Use **Start Labelling** → **Draw Bounding Boxes** on the imported images.
6. Select the project and click **Train Model**. Training can take 30 minutes to 24 hours depending on dataset size.

### 2. Create the DynamoDB table
1. Create a table with partition key `Name` (string).
2. For each student, add an item with `Name` (string), `Rollno` (number), and `Count` (number, starting at 0).

### 3. Create the Lambda functions

**AttendFunction** — increments a student's count when recognized:
```python
import json
import boto3

dynamo = boto3.resource("dynamodb")
table = dynamo.Table("AwsAttendTable")  # your table name

def lambda_handler(event, context):
    res = table.get_item(Key={"Name": event['queryStringParameters']['Name']})
    count = res['Item']['Count'] + 1
    item = {"Rollno": res["Item"]['Rollno'], "Count": count, "Name": res['Item']['Name']}
    table.put_item(Item=item)
    return "Successful"
```

**FetchFunction** — returns all attendance records for the dashboard:
```python
import json
import boto3

dynamo = boto3.resource("dynamodb")
table = dynamo.Table("AwsAttendTable")  # your table name

def lambda_handler(event, context):
    response = table.scan()
    data = []
    for item in response['Items']:
        item['Rollno'] = str(item['Rollno'])
        item['Count'] = str(item['Count'])
        data.append(item)
    return {
        "statusCode": 200,
        "headers": {
            'Access-Control-Allow-Origin': '*',
            'Access-Control-Allow-Credentials': True,
            'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE',
            'Access-Control-Allow-Headers': 'Content-Type, Authorization',
        },
        "body": json.dumps(response["Items"])
    }
```

For each function: attach the **AmazonDynamoDBFullAccess** policy to its execution role, add an **API Gateway** trigger (REST API for Attend, HTTP API for Fetch), and configure `Name` as a query string parameter on the Attend endpoint.

**Test event for AttendFunction:**
```json
{
  "queryStringParameters": {
    "Name": "Tuba"
  }
}
```

### 4. Capture & recognize (`attendance.py`)
Runs on the capture device. Every hour, for 6 iterations, it:
1. Captures a frame from the webcam
2. Uploads it to S3
3. Sends it to Rekognition for recognition against your trained model
4. Calls the Attend API endpoint with the recognized name

**Important:** never hardcode AWS access keys in this script. Instead, configure credentials via `aws configure` (uses `~/.aws/credentials`) or environment variables, and let `boto3` pick them up automatically:
```python
client = boto3.client('rekognition', region_name='us-east-1')
clients3 = boto3.client('s3', region_name='us-east-1')
```
Also update `ProjectVersionArn` with your own trained model's ARN, and the S3 bucket name / Attend API URL with your own values.

### 5. Frontend dashboard
`index.html` renders a simple table; `script.js` fetches from your **Fetch** API Gateway endpoint on page load and populates the rows; `style.css` handles styling.

Update the fetch URL in `script.js` to point to your own Fetch API Gateway endpoint:
```javascript
fetch('https://<your-api-id>.execute-api.<region>.amazonaws.com/default/FetchFunction')
```

---

## Project Structure

```
├── app.py                # Application entry point
├── main.py                # Basic camera capture utility
├── attendance.py          # Hourly capture + recognition + attendance marking
├── index.html              # Dashboard markup
├── style.css                # Dashboard styling
├── script.js                 # Fetches and renders attendance data
├── requirements.txt        # Python dependencies
├── scaler.joblib             # Saved model artifact (if used for preprocessing)
└── dbms.pdf                  # Project documentation
```

---

## Security Notes

- **Never commit AWS access keys** to a public repo. Use `aws configure`, IAM roles, or environment variables instead.
- If any AWS keys have previously been hardcoded anywhere in this project's history, rotate them immediately in the IAM console and consider the old ones compromised.
- Restrict the Lambda execution role to only the permissions it needs (e.g. scope down from full DynamoDB access to just the specific table) once the project is stable.

---

## References

- [Face Detection Attendance Management System (reference repo)](https://github.com/CriMenio/Face-Detection-Attendance-Management-System)
- [AWS Rekognition Custom Labels](https://aws.amazon.com/rekognition/custom-labels-features/)
