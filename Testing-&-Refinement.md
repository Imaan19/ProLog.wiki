#  Testing & Refinement  

The Car Fault Diagnosis Expert System has been tested to ensure accuracy, reliability, and robustness.  

---

##  1. Types of Testing Performed
- Black-box Testing: Testing how the system responds to different symptoms.  
- Edge Case Testing: Checking system behavior for unknown or incorrect inputs.  
- Confidence Level Validation: Ensuring probabilities align with real-world data.  

---

##  2. Example Test Cases* 
The table below shows sample test cases and expected results:

| Test # | Input Symptoms | Expected Output | Result |
|--------|---------------|----------------|--------|
| 1      | `blue_smoke`  | "Replace piston rings" |  Pass |
| 2      | `engine_wont_start, knocking_sound` | "Dead battery or faulty starter" |  Pass |
| 3      | `unknown_symptom` | "Unknown symptom detected" |  Pass |
| 4      | `low_fuel_efficiency` | "Replace fuel filter" |  Pass |

📸 **Screenshot to Include:**  
✅ **Take a screenshot of your actual test cases inside Prolog.**  

---