# IBM Cloud Computing Internship

## Cloudant Database, Text-to-Speech and Speech-to-Text

This repository documents practical activities completed as part of the IBM Cloud Computing Internship. It covers the provisioning and use of IBM Cloudant, along with the implementation of IBM Watson Text-to-Speech (TTS) and Speech-to-Text (STT) services using the Linux terminal.

---

## Table of Contents

1. Project Overview
2. Technologies and Tools
3. Activity 1: IBM Cloudant Database Setup
4. Activity 2: IBM Watson Text-to-Speech
5. Activity 3: IBM Watson Speech-to-Text
6. Execution Environment and Commands
7. Combined Project Workflow
8. Security and Best Practices
9. Learning Outcomes
10. Conclusion
11. References

---

## 1. Project Overview

This internship work provides practical exposure to IBM Cloud services and cloud-based Artificial Intelligence.

The activities covered in this repository are:

- **IBM Cloudant:** Provisioning a managed, document-oriented NoSQL database service and creating databases containing JSON documents.
- **Text-to-Speech (TTS):** Converting written text into spoken audio using IBM Watson.
- **Speech-to-Text (STT):** Converting audio input into written text using IBM Watson.

The Cloudant activity introduces cloud database provisioning and document storage. The TTS and STT activities demonstrate how IBM Watson services can be accessed through API credentials and service endpoints from a Linux environment.

## 2. Technologies and Tools

| Technology / Tool | Purpose |
|---|---|
| IBM Cloud | Cloud computing platform |
| IBM Cloudant | Managed document-oriented NoSQL database |
| IBM Watson Text to Speech | Converts text into spoken audio |
| IBM Watson Speech to Text | Converts audio into written text |
| IAM with Legacy Authentication | Cloudant service plan selected for the setup |
| REST API | Communication with IBM Watson cloud services |
| Linux (Ubuntu) | Operating system and execution environment |
| Linux Terminal | Running commands and configuring environment variables |
| ALSA (`aplay`) | Playing generated audio files |
| JSON | Document format used by Cloudant |

---

# 3. Activity 1: IBM Cloudant Database Setup

## 3.1 Overview

**IBM Cloudant** is a managed, document-oriented NoSQL database service available on IBM Cloud. It stores data as JSON documents inside databases and can be accessed through its web-based dashboard and APIs.

## 3.2 Prerequisites

Before starting, ensure that you have:

- An active IBM Cloud account.
- Access to the IBM Cloud Console.
- The required permissions to create service instances and resources.

## 3.3 Create an IBM Cloudant Instance

1. Sign in to the [IBM Cloud Console](https://cloud.ibm.com/).
2. Open **Catalog**.
3. Search for **Cloudant**.
4. Select the service plan that provides **IAM with Legacy Authentication**, as specified for this setup.
5. Select the required region and resource group, if prompted.
6. Enter an instance name. You can choose any suitable name, for example:
   - `cloudant-3k`
   - `cloudant-x10`
   - Your own name or project identifier.
7. Review the configuration and click **Create**.

Wait for the service instance to finish provisioning.

## 3.4 Access the Cloudant Instance

1. In the IBM Cloud Console, open the navigation menu.
2. Select **Resource List**.
3. Locate the **Databases** category.
4. Find the Cloudant instance you created.
5. Select the instance name to open the Cloudant dashboard.

## 3.5 Create a Database and Documents

After opening the Cloudant dashboard:

1. Navigate to the database section.
2. Create a new database and provide a suitable name.
3. Open the database.
4. Create documents within it.

Cloudant stores records as JSON documents. A database can contain multiple documents, each representing an individual data record.

### Example JSON Document

```json
{
  "name": "Sample Student",
  "department": "Computer Science",
  "skills": ["HTML", "CSS", "JavaScript"],
  "status": "active"
}
```

This is an illustrative example. Replace the sample fields with data relevant to your project.

## 3.6 Cloudant Resource Structure

```text
IBM Cloud
└── Resource List
    └── Databases
        └── Cloudant Service Instance
            └── Database
                ├── Document 1
                ├── Document 2
                └── Document 3
```

---

# 4. Activity 2: IBM Watson Text-to-Speech

## 4.1 Overview

**Text-to-Speech (TTS)** is an AI-powered technology that converts written text into natural-sounding speech.

IBM Watson Text to Speech uses speech synthesis capabilities to generate audio from textual input. It allows applications to produce spoken responses, making information more accessible and enabling voice-based interactions.

### Working Principle

1. The user provides textual input.
2. The application sends the text to the IBM Watson Text to Speech service.
3. The service processes the input using its speech synthesis capabilities.
4. The generated speech is returned as an audio response.
5. The audio output can be saved and played on the local system.

### Applications

- Voice assistants.
- Accessibility solutions.
- Automated announcements.
- E-learning applications.
- Voice-enabled applications.

## 4.2 Create a Text-to-Speech Service Instance

1. Navigate to the **Catalog** section in IBM Cloud.
2. Search for **Text to Speech**.
3. Select the IBM Watson Text to Speech service.
4. Configure the required service details and select an available pricing plan.
5. Create the service instance.

Once the instance is successfully created, navigate to the **Manage** section of the service.

Under the service credentials section, obtain the following details:

- API Key
- Service URL

These credentials are required to authenticate API requests and establish communication with the IBM Watson Text to Speech service.

## 4.3 Implement Text-to-Speech

1. Navigate to the **Getting Started** section of the Text to Speech service.
2. Review the available documentation and sample implementation.
3. Copy the provided Text-to-Speech command.
4. Open the Linux terminal.
5. Export the API key and service URL obtained from the Manage section.
6. Execute the command copied from the Getting Started section.
7. Play the generated audio file using the `aplay` command.

### Commands Executed in the Linux Terminal

**Command 1: Export the API Key**

```bash
export IBM_TTS_KEY=your_api_key
```

Replace `your_api_key` with the API key obtained from the Manage section of the IBM Cloud service instance.

**Command 2: Export the Service URL**

```bash
export IBM_TTS_URL=your_service_url
```

Replace `your_service_url` with the service URL obtained from the Manage section.

**Command 3: Execute the Text-to-Speech Code**

Execute the command provided in the **Getting Started** section of the IBM Watson Text to Speech service.

This command uses the exported credentials to send the textual input to IBM Cloud and generates the corresponding audio file.

**Command 4: Play the Generated Audio**

```bash
aplay file.wav
```

This command plays the generated WAV audio file through the system's audio output device.

---

# 5. Activity 3: IBM Watson Speech-to-Text

## 5.1 Overview

**Speech-to-Text (STT)** is an AI-powered technology that converts spoken language into written text.

IBM Watson Speech to Text processes audio input and identifies spoken words using speech recognition technology. It generates a textual transcription that can be used for documentation, communication, and other automated applications.

### Working Principle

1. The user provides an audio recording as input.
2. The application sends the audio file to the IBM Watson Speech to Text service.
3. The service analyzes the audio and recognizes the spoken language.
4. The recognized speech is returned in textual format.
5. The transcribed text is displayed or stored locally.

### Applications

- Automatic transcription.
- Voice-controlled applications.
- Meeting documentation.
- Accessibility solutions.
- Voice-based search systems.

## 5.2 Create a Speech-to-Text Service Instance

1. Navigate to the **Catalog** section of IBM Cloud.
2. Search for **Speech to Text**.
3. Select the IBM Watson Speech to Text service.
4. Configure the service details and select an available pricing plan.
5. Create the service instance.

After successful creation, navigate to the **Manage** section.

Access the service credentials to obtain:

- API Key
- Service URL

These credentials are required to establish an authenticated connection with the Speech-to-Text service.

## 5.3 Implement Speech-to-Text

1. Navigate to the **Getting Started** section of the Speech to Text service.
2. Review the provided documentation and sample implementation.
3. Copy the Speech-to-Text command provided by IBM Cloud.
4. Open the Linux terminal.
5. Export the API key and service URL obtained from the Manage section.
6. Execute the command copied from the Getting Started section.
7. Provide the audio input as required by the implementation.
8. View the recognized speech in the terminal output.

### Commands Executed in the Linux Terminal

**Command 1: Export the API Key**

```bash
export IBM_STT_KEY=your_api_key
```

Replace `your_api_key` with the API key obtained from the Manage section of the IBM Cloud service instance.

**Command 2: Export the Service URL**

```bash
export IBM_STT_URL=your_service_url
```

Replace `your_service_url` with the service URL obtained from the Manage section.

**Command 3: Execute the Speech-to-Text Code**

Execute the command provided in the **Getting Started** section of the IBM Watson Speech to Text service.

The command uses the exported API credentials to connect to IBM Cloud, process the audio input, and return the recognized speech as text.

---

# 6. Execution Environment and Commands

The TTS and STT activities were implemented using the Linux operating system. The Linux terminal was used for:

- Accessing and configuring IBM Cloud service credentials.
- Exporting API keys and service URLs as environment variables.
- Executing the commands provided in the Getting Started documentation.
- Generating audio output using Text-to-Speech.
- Playing generated audio files using the `aplay` utility.
- Processing audio input using Speech-to-Text.
- Displaying the recognized text in the terminal.

### Combined TTS and STT Command Reference

```bash
# Text-to-Speech API credentials
export IBM_TTS_KEY=your_api_key
export IBM_TTS_URL=your_service_url

# Execute the Text-to-Speech command
# Use the command from IBM Cloud Getting Started.

# Play the generated audio file
aplay file.wav

# Speech-to-Text API credentials
export IBM_STT_KEY=your_api_key
export IBM_STT_URL=your_service_url

# Execute the Speech-to-Text command
# Use the command from IBM Cloud Getting Started.
```

**Note:** The actual service-specific commands are obtained from the **Getting Started** section of each IBM Watson service. The placeholders above must be replaced with the credentials and service URLs from the corresponding service instances.

---

# 7. Combined Project Workflow

```text
                         IBM CLOUD
                             |
             ---------------------------------
             |                               |
        IBM Cloudant                    Watson AI Services
             |                               |
       Create Instance             -------------------------
             |                     |                       |
       Resource List             Text-to-Speech        Speech-to-Text
             |                     |                       |
        Open Cloudant          Create Instance          Create Instance
             |                     |                       |
       Create Database           Manage                  Manage
             |                     |                       |
       Create Documents        API Key + URL           API Key + URL
             |                     |                       |
       JSON Document          Getting Started          Getting Started
                                   |                       |
                              Export Variables        Export Variables
                                   |                       |
                              Linux Terminal          Linux Terminal
                                   |                       |
                                Text Input              Audio Input
                                   |                       |
                              Audio Output              Text Output
                                   |                       |
                                aplay                 Transcription
```

## Expected Results

### IBM Cloudant

- A Cloudant service instance is provisioned.
- The instance is accessible through the IBM Cloud Resource List.
- Databases can be created within the Cloudant dashboard.
- Multiple JSON documents can be stored inside a database.

### Text-to-Speech

- **Input:** Written text.
- **Output:** Generated speech in WAV audio format.

The service converts the provided textual input into an audio file that can be played locally.

### Speech-to-Text

- **Input:** Audio recording.
- **Output:** Recognized and transcribed text.

The service processes an audio recording and generates its corresponding textual transcription.

---

# 8. Security and Best Practices

- Do not publish API keys, passwords, service credentials, or other secrets in a public GitHub repository.
- Store credentials in environment variables or a secure secrets manager.
- Do not commit files containing actual credentials.
- Grant only the permissions required by the application.
- Use meaningful names for service instances, databases, and documents.
- Avoid storing unnecessary personal or sensitive information in test databases.
- Replace all example values and placeholders with the appropriate values only in your local environment.

---

# 9. Learning Outcomes

Through these activities, the following concepts were explored:

- Navigating the IBM Cloud platform and service catalog.
- Creating and managing cloud service instances.
- Provisioning a managed NoSQL database using IBM Cloudant.
- Creating databases and storing JSON documents.
- Generating and accessing API credentials.
- Understanding API keys and service endpoints.
- Integrating IBM Watson AI services.
- Understanding speech synthesis and speech recognition.
- Executing cloud service commands using the Linux terminal.
- Working with environment variables in Linux.
- Understanding cloud-based REST API integration.
- Exploring practical applications of Artificial Intelligence and cloud computing.

---

# 10. Conclusion

These activities provided practical exposure to IBM Cloud and its database and AI-powered services.

The Cloudant activity demonstrated the process of provisioning a managed NoSQL database, accessing the service through the IBM Cloud Resource List, and creating databases containing JSON documents.

The Text-to-Speech and Speech-to-Text activities demonstrated how IBM Watson services can convert between textual and audio formats. The process of creating service instances, retrieving API credentials from the Manage section, referring to the Getting Started documentation, exporting environment variables, and executing commands through the Linux terminal helped develop an understanding of cloud service integration and practical API implementation.

Overall, these activities highlight the role of IBM Cloud services in building data-driven, intelligent, accessible, and voice-enabled applications.

---

# 11. References

- [IBM Cloud Console](https://cloud.ibm.com/)
- [IBM Cloudant Documentation](https://cloud.ibm.com/docs/Cloudant)
- [IBM Watson Text to Speech Documentation](https://cloud.ibm.com/docs/text-to-speech)
- [IBM Watson Speech to Text Documentation](https://cloud.ibm.com/docs/speech-to-text)

---

**Internship:** IBM Cloud Computing  
**Activities:** Cloudant Database Setup, Text-to-Speech and Speech-to-Text  
**Cloud Platform:** IBM Cloud  
**Services:** IBM Cloudant, IBM Watson Text to Speech, IBM Watson Speech to Text  
**Operating System:** Linux (Ubuntu)  
**Execution Environment:** Linux Terminal
