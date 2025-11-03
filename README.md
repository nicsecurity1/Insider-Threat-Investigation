# 🕵️ CyberDefenders: OSINT & Digital Forensics Case Study (Lespion Lab)

## 🚀 Project Goal

This project simulates a **Digital Forensics and Incident Response (DFIR)** task focused on an **Insider Threat** investigation. The primary goal was to identify a suspect who compromised a client's network and reconstruct their profile and attack actions using provided digital artifacts (a GitHub URL, an office photo, and a webcam image).

This project showcases expertise in **Open-Source Intelligence (OSINT)** gathering, basic **cryptography (Base64 decoding)**, and **image reverse searching** to quickly pivot from digital evidence to real-world identity and location intelligence.

---

## 🎯 Key Learning Objectives

* **Pivoting and OSINT:** Using initial artifacts (like a GitHub profile) to locate related social media, gaming, and professional accounts.
* **Artifact Analysis:** Extracting hidden and encoded information (**API Keys, Passwords**) from source code files.
* **Reverse Image Searching:** Utilizing tools like TinEye to identify locations from image metadata or visual landmarks.
* **Geolocation:** Pinpointing real-world locations (cities, countries) based on travel posts and environmental clues.
* **Malware Identification:** Recognizing repositories associated with common cryptocurrency mining tools.

---

## 🛠️ Tools and Techniques Used

| Category | Tool / Technique | Purpose in Project |
| :--- | :--- | :--- |
| **Code Analysis** | Base64 Decoding (Online Tool) | Decrypting the plaintext password hidden in the source code. |
| **OSINT** | Google Search | Locating associated accounts (Steam, Instagram) and public information. |
| **Image Forensics** | TinEye / Reverse Image Search | Identifying the location of buildings and IP camera images. |
| **Log Analysis** | `ctrl+f` (Simulated File Search) | Finding key strings like 'password' and 'xmrig' within the provided files/data. |
| **Malware Reconnaissance** | GitHub Repository Search | Identifying tools related to the attack (e.g., `xmrig` miner). |

---

## 🔍 Step-by-Step Investigation Findings

The investigation successfully established a profile for the insider, **EMarseille99**, by following a logical sequence from the digital artifacts to real-world intelligence.

### Phase 1: GitHub Artifact Analysis (Attack Actions)

#### 1. API Key Extraction

The suspect's GitHub repository contained an API key within the source code file.
* **Question:** What API key did the insider add to his GitHub repositories?
* **Finding:** The exposed API key is **`aJFRaLHjMXvYZgLPwiJkroYLGRkNBW`**.
<img width="589" height="332" alt="image" src="https://github.com/user-attachments/assets/0219a8ab-2d4a-4571-9a14-04c8ace10f45" />
<img width="594" height="228" alt="image" src="https://github.com/user-attachments/assets/ee2e58d5-eeac-4bcf-8d59-4d0d7c063960" />

#### 2. Plaintext Password Theft

A separate code file contained a plaintext password encoded using Base64, suggesting poor security practice or an attack staging area.
* **Question:** What plaintext password did the insider add to his GitHub repositories?
* **Finding:** The Base64 encoded string (`U3VycnlYNB0kZzJvdlRtOTk=`) decoded to the plaintext password: **`PicassoBaguette99`**.
<img width="602" height="327" alt="image" src="https://github.com/user-attachments/assets/e09eed31-c25e-4865-8650-71f7a73294b9" />
<img width="542" height="285" alt="image" src="https://github.com/user-attachments/assets/005defc3-a434-442c-b7c9-e207f1553167" />

#### 3. Malware Identification

The suspect's profile revealed a clear intent toward resource compromise.
* **Question:** What cryptocurrency mining tool did the insider use?
* **Finding:** The suspect forked a repository named **`xmrig`**, a common **RandomX CPU/GPU miner**.
<img width="504" height="131" alt="image" src="https://github.com/user-attachments/assets/8b67c10e-badd-4f2b-bb31-f8f96a22584b" />

---

### Phase 2: OSINT Profile Building

#### 4. Gaming Account Linkage

Pivoting from the GitHub profile name led to associated social media and gaming accounts.
* **Question:** On which gaming website did the insider have an account?
* **Finding:** The insider had an account on **Steam**.

#### 5. Social Media Linkage

* **Question:** What is the link to the insider Instagram profile?
* **Finding:** The full link to the profile is **`https://www.instagram.com/emarseille99/`**.

#### 6. Suspect Travel Tracking

Analyzing the suspect's social media posts provided critical travel intelligence.
* **Question:** Which country did the insider visit on her holiday?
* **Finding:** The post featuring the Marina Bay Sands confirmed a visit to **Singapore**.

#### 7. Family Residence Identification

* **Question:** Which city does the insider family live in?
* **Finding:** Posts showing the Burj Khalifa and the UAE flag determined the family resides in **Dubai**.

---

### Phase 3: Geolocation and Current Tracking

#### 8. Company Location Mapping

An image file provided a clue about the company's physical location.
* **Question:** The image shows a picture of the building. Which city is the company located in?
* **Finding:** The image showed the 'Hippodrome Theatre', locating the company office in **Birmingham**, UK.

#### 9. Current Tracking Intelligence

The final piece of intelligence tracked the suspect's movement after the incident.
* **Question:** Our intelligence team spotted the target with this IP camera. Which state is this camera in?
* **Finding:** Using a reverse image search (TinyEye), the landmark was identified as Notre Dame, placing the IP camera in **Indiana**.

---

## 💡 Conclusion and Triage Summary

The investigation successfully established a strong profile for the insider, **EMarseille99**, linking them to both technical attack artifacts and critical geolocation intelligence. The findings confirm the malicious intent (crypto-mining, password exposure) and narrow the suspect's current whereabouts down to **Indiana**, providing actionable intelligence for law enforcement.
