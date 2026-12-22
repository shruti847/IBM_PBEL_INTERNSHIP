# IBM Cloud Internship Project
## Text-to-Speech and Speech-to-Text Using IBM Watson

## 1. Introduction

This project demonstrates the implementation of two AI-powered speech processing services offered by IBM Cloud: **Text-to-Speech (TTS)** and **Speech-to-Text (STT)**.

The project utilizes IBM Watson's cloud-based services to convert written text into spoken audio and recognize spoken language by converting audio input into text.

Both services are integrated using their respective API credentials and service URLs obtained through the IBM Cloud platform. The implementation and execution are performed using the Linux operating system and terminal.

## 2. Project Objectives

The primary objectives of this project are:

- To understand the practical applications of Artificial Intelligence in speech processing.
- To explore IBM Cloud and its Watson AI services.
- To implement Text-to-Speech functionality using IBM Watson.
- To implement Speech-to-Text functionality using IBM Watson.
- To understand cloud service provisioning and API integration.
- To gain practical experience working with Linux terminal commands and cloud-based services.

## 3. Technologies and Tools Used

| Technology | Description |
|---|---|
| IBM Cloud | Cloud computing platform |
| IBM Watson Text to Speech | Converts text into spoken audio |
| IBM Watson Speech to Text | Converts audio into written text |
| Linux (Ubuntu) | Operating system |
| Python | Programming language (if applicable to the Getting Started example) |
| REST API | Communication between the application and IBM Cloud |
| Terminal | Development and execution environment |
| ALSA (aplay) | Audio playback utility |

## 4. Understanding the Services

### 4.1 Text-to-Speech (TTS)

Text-to-Speech is an AI-powered technology that converts written text into natural-sounding speech.

IBM Watson Text to Speech uses advanced speech synthesis capabilities to generate audio from textual input. It allows applications to produce spoken responses, making information more accessible and enabling voice-based interactions.

**Working Principle:**

1. The user provides textual input.
2. The application sends the text to the IBM Watson Text to Speech service.
3. The service processes the input using its speech synthesis capabilities.
4. The generated speech is returned as an audio response.
5. The audio output can be saved and played on the local system.

**Applications:**
- Voice assistants.
- Accessibility solutions.
- Automated announcements.
- E-learning applications.
- Voice-enabled applications.

### 4.2 Speech-to-Text (STT)

Speech-to-Text is an AI-powered technology that converts spoken language into written text.

IBM Watson Speech to Text processes audio input and identifies spoken words using speech recognition technology. It generates a textual transcription that can be used for documentation, communication, and other automated applications.

**Working Principle:**

1. The user provides an audio recording as input.
2. The application sends the audio file to the IBM Watson Speech to Text service.
3. The service analyzes the audio and recognizes the spoken language.
4. The recognized speech is returned in textual format.
5. The transcribed text is displayed or stored locally.

**Applications:**
- Automatic transcription.
- Voice-controlled applications.
- Meeting documentation.
- Accessibility solutions.
- Voice-based search systems.

## 5. Implementation and Execution

The implementation was carried out using IBM Cloud services and the Linux terminal.

### Step 1: Access IBM Cloud

Visit the IBM Cloud platform and log in using your registered account.

Official website: https://cloud.ibm.com/

### Step 2: Create a Text-to-Speech Service Instance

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

### Step 3: Implement Text-to-Speech

1. Navigate to the **Getting Started** section of the Text to Speech service.
2. Review the available documentation and sample implementation.
3. Copy the provided Text-to-Speech command.
4. Open the Linux terminal.
5. Export the API key and service URL obtained from the Manage section.
6. Execute the command copied from the Getting Started section.
7. Play the generated audio file using the `aplay` command.

**Commands executed in the Linux terminal:**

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

### Step 4: Create a Speech-to-Text Service Instance

Follow a similar procedure to configure the Speech-to-Text service.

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

### Step 5: Implement Speech-to-Text

1. Navigate to the **Getting Started** section of the Speech to Text service.
2. Review the provided documentation and sample implementation.
3. Copy the Speech-to-Text command provided by IBM Cloud.
4. Open the Linux terminal.
5. Export the API key and service URL obtained from the Manage section.
6. Execute the command copied from the Getting Started section.
7. Provide the audio input as required by the implementation.
8. View the recognized speech in the terminal output.

**Commands executed in the Linux terminal:**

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

## 6. Execution Environment

The project was implemented using the Linux operating system.

The Linux terminal was used for:

- Accessing and configuring IBM Cloud service credentials.
- Exporting API keys and service URLs as environment variables.
- Executing the commands provided in the Getting Started documentation.
- Generating audio output using Text-to-Speech.
- Playing generated audio files using the `aplay` utility.
- Processing audio input using Speech-to-Text.
- Displaying the recognized text in the terminal.

### Commands Used

```bash
# Export Text-to-Speech API key
export IBM_TTS_KEY=your_api_key

# Export Text-to-Speech service URL
export IBM_TTS_URL=your_service_url

# Execute the Text-to-Speech command
# (Use the command from IBM Cloud Getting Started)

# Play the generated audio file
aplay file.wav

# Export Speech-to-Text API key
export IBM_STT_KEY=your_api_key

# Export Speech-to-Text service URL
export IBM_STT_URL=your_service_url

# Execute the Speech-to-Text command
# (Use the command from IBM Cloud Getting Started)
```

## 7. Project Workflow

```text
                    IBM CLOUD
                        |
                 Service Catalog
                        |
             -----------------------
             |                     |
        Text to Speech        Speech to Text
             |                     |
       Create Instance       Create Instance
             |                     |
          Manage                  Manage
             |                     |
       API Key + URL         API Key + URL
             |                     |
        Getting Started      Getting Started
             |                     |
        Sample Command        Sample Command
             |                     |
        Export Variables     Export Variables
             |                     |
        Linux Terminal       Linux Terminal
             |                     |
        Text Input            Audio Input
             |                     |
       Audio Output          Text Output
             |                     |
        aplay command         Transcription
```

## 8. Expected Results

### Text-to-Speech

The service successfully converts the provided textual input into an audio file.

**Input:** Written text.

**Output:** Generated speech in WAV audio format.

### Speech-to-Text

The service processes an audio recording and generates its corresponding textual transcription.

**Input:** Audio recording.

**Output:** Recognized and transcribed text.

## 9. Learning Outcomes

Through this project, the following concepts were explored:

- Understanding IBM Cloud and its service catalog.
- Creating and managing cloud service instances.
- Generating and accessing API credentials.
- Understanding API keys and service endpoints.
- Integrating IBM Watson AI services.
- Understanding speech synthesis and speech recognition.
- Executing cloud service commands using the Linux terminal.
- Working with environment variables in Linux.
- Understanding cloud-based REST API integration.
- Exploring practical applications of Artificial Intelligence.

## 10. Conclusion

This project provided practical exposure to IBM Cloud and its AI-powered speech processing services.

By implementing Text-to-Speech and Speech-to-Text using IBM Watson, the project demonstrated how cloud-based Artificial Intelligence can facilitate communication between textual and audio formats.

The process of creating service instances, retrieving API credentials from the Manage section, referring to the Getting Started documentation, exporting environment variables, and executing the provided commands through the Linux terminal helped develop an understanding of cloud service integration and practical API implementation.

Overall, the project highlights the applications of IBM Watson services in developing intelligent, accessible, and voice-enabled applications.

---

**Project:** Text-to-Speech and Speech-to-Text Using IBM Watson

**Internship Domain:** IBM Cloud Computing

**Cloud Platform:** IBM Cloud

**Services:** IBM Watson Text to Speech and Speech to Text

**Operating System:** Linux (Ubuntu)

**Execution Environment:** Linux Terminal
