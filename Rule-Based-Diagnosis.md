#  Rule-Based Diagnosis  

The **Car Fault Diagnosis Expert System** applies **IF-THEN rules** to determine car faults based on symptoms.  

---

## ** 1. How Diagnosis Works**  
When a **symptom** is provided, the system:  
1. **Checks for possible causes** in the knowledge base.  
2. **Finds the best solution** for the identified cause.  
3. **Returns a confidence level** for the diagnosis.  

---

## ** 2. How Rules are Applied**  
The expert system processes the input and finds the most likely fault using **logical rules**.  

![image](https://github.com/user-attachments/assets/16297445-eff2-4a20-a776-f9a39c9976e4)

---

## ** 3. Example of a Single Symptom Diagnosis**  
To see how the system diagnoses a single symptom, run the following command in **SWI-Prolog** and observe the result.

![image](https://github.com/user-attachments/assets/45ed633c-3571-4857-aed9-c7efcb0ccd46)

---

## ** 4. Diagnosing Multiple Symptoms**  
The expert system can handle **multiple symptoms at once** and provide multiple diagnoses.  

![image](https://github.com/user-attachments/assets/717c4e08-704a-47d4-a3f8-c7851a859a38)

---