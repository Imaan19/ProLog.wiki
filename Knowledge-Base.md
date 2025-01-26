#  Knowledge Base

The knowledge base consists of **facts and rules** that help diagnose car faults.

---

## ** 1. Symptoms & Causes**  
Each **symptom** is linked to a **possible cause** with a confidence level (probability).  
![image](https://github.com/user-attachments/assets/4d84645a-ff06-48e9-a5d0-9296d7a29e96)
![image](https://github.com/user-attachments/assets/e8928087-bbbd-49a3-b1a3-a68300eb93a8)

### **Example Prolog Facts:**
```prolog
symptom(overheating, coolant_leak, 0.8).
symptom(no_ac_cooling, low_refrigerant, 0.8).
symptom(engine_wont_start, dead_battery, 0.9).
symptom(blue_smoke, burning_oil, 0.9).
symptom(squealing_brakes, worn_brake_pads, 0.95).
```prolog

### **How the Knowledge Base Work**
The expert system checks symptoms and finds the most likely causes.



![image](https://github.com/user-attachments/assets/68a98e19-303c-482c-a42f-0a078da01b80)


