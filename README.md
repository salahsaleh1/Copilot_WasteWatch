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

From Image we can see on jar there is handwritten text which will help agent to calculate Aqueous and organic volumn. 
In below demo video user upload photo of jar, Agent will take the photo and analyze it. Agent extract text from image and also analyze liquid quantity in jar. Type of liquid and quantity combined is used to calculate Aqueous and Organic volumn.

---

https://github.com/user-attachments/assets/36f3363a-c495-4154-a0f7-2a95f3aa7c6c




