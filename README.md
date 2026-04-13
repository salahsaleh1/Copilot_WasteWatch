# 🧪 Aqueous vs. Organic Volume Calculator — Automated Lab Label Intelligence

Modern analytical laboratories handle hundreds of solvent mixtures and prepared solutions every week. Traditionally, lab assistants had to manually walk around the lab, read handwritten labels from reagent jars, record solution descriptions and volumes, and then calculate the aqueous vs. organic composition. This process was slow, error-prone, and disruptive to workflow.

The **Aqueous vs. Organic Volume Calculator Agent** eliminates that manual burden through automation. By simply uploading an image of a chemical jar label, the system intelligently extracts handwritten and printed text, identifies the solution composition, calculates how full the container is, and determines aqueous vs. organic volume distributions in milliliters. It additionally validates preparation and expiration dates, flags errors, and stores structured results directly in a SharePoint list for downstream reporting and audit compliance.

---

## 🎯 What Problem Does This Agent Solve?

Laboratories previously relied on manual inspection and handwritten notes to document solution details—consuming significant time while introducing opportunities for human error. Assistants needed to:

- Physically inspect each jar
- Interpret often-messy label text
- Calculate volume percentages
- Determine aqueous/organic splits
- Digitally log results

This agent removes that friction entirely.

---

## 🚀 How It Works

1. **Upload a photo** of a jar’s label.
2. The agent:
   - Extracts the relevant text fields using OCR
   - Parses solution composition (ratio, single component, salts/surfactants, acids)
   - Calculates aqueous and organic volume portions
   - Validates preparation/expiration dates
   - Determines fill level (subtracting 10% overhead air volume)
   - Writes structured results to SharePoint

3. Results are delivered instantly—accurate and ready for digital auditing.

<img width="690" height="1036" alt="calculate" src="https://github.com/user-attachments/assets/de8beb54-7776-438d-bd2f-55a827c03619" />


---

## ⏱️ Real Impact

Before automation:
- Per lab, per resource, **8–10 hours per week** were spent on manual calculations.

After deploying this agent:
- Time savings across the lab environment are significant
- Accuracy and compliance improve
- Data becomes centrally accessible and searchable

This automated approach transforms low-value manual tasks into a streamlined digital workflow—making laboratory operations smarter, faster, and more reliable.

---


## Demo
Let us use below image to calculate how much quantity is Aqueous and how much quantity is Organic:

![New2](https://github.com/user-attachments/assets/13636b9e-54c3-4c69-afd5-74d0118cc124)

---

From Image we can see on jar there is handwritten text which will help agent to calculate Aqueous and organic volumn. <br/><br/>


---

https://github.com/user-attachments/assets/36f3363a-c495-4154-a0f7-2a95f3aa7c6c

<br/>

In above demo video user upload photo of jar, Agent will take the photo and analyze it. Agent extract text from image and also analyze liquid quantity in jar. Type of liquid and quantity combined is used to calculate Aqueous and Organic volumn<br/>
## Agent Workflow (Step-by-Step)

1. Accepts a user request to calculate solution volume and prompts for an image upload.
2. Receives the uploaded image and performs analysis using OCR to extract label text.
3. Identifies key details such as Description, preparation info, and date.
4. Auto-populates adaptive card with the extracted data for user verification.
5. Processes and submits the data into SharePoint, confirming successful entry.

---

## Please find below Agent topic screenshot

![wasteWatch1](https://github.com/user-attachments/assets/5c1a0d5d-efec-49d8-8f0f-d2f4063adabe)
<br/>

1. The agent is triggered automatically when the user asks to calculate volume.
2. It prompts the user to upload an image file and stores it in a variable (`varImageFile`).
3. Displays a message to the user indicating that image analysis is in progress.
4. Extracts the uploaded image content from activity attachments.
5. Stores the image data into another variable (`varImageContent`) for further processing (e.g., OCR or AI analysis).
---

![wasteWatch2](https://github.com/user-attachments/assets/cad86024-e111-4701-a9da-cb6d278e5a3b)
<br/>

6. Passes the extracted image content to an AI prompt/model (`Cal_new`) for analysis.
7. Uses the first image attachment as input to the model for text extraction and prediction.
8. Receives the model output as a structured record (`predictionOutput`).
9. Parses the model response from JSON format into a usable variable (`varJSONPromptOutput`).
10. Displays the calculated result (e.g., total quantity/volume) back to the user.
---

![wasteWatch3](https://github.com/user-attachments/assets/e432f6ba-07d1-4119-82d3-de40044325bd)
<br/>

11. Displays an adaptive card with extracted chemical label details in a structured form.
12. Auto-fills fields such as description, prep number, dates, initials, and volume values.
13. Allows the user to review and manually edit the extracted information if needed.
14. Provides confirmation options (Yes/No) to validate whether the data is correct.
15. Captures the user’s response for further processing (e.g., proceed or reprocess).
---

![wasteWatch4](https://github.com/user-attachments/assets/c97291f3-a927-4b28-8814-7768568fb790)
<br/>

16. Evaluates user confirmation from the adaptive card (checks if response is "Yes").
17. If confirmed, displays a message indicating data is being entered into the system.
18. Sends the validated data (description, volume, dates, etc.) to a Power Automate flow for backend processing.
19. If the user selects "No", prompts re-analysis by asking the user to upload the image again.
20. Repeats the process loop until valid and confirmed data is obtained.



