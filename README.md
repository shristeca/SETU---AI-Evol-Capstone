# Physics-Informed Neural Network for Water Temperature Prediction

## 1. Project Overview

This project investigates whether a **Physics-Informed Neural Network (PINN)** can accurately predict how water temperature changes over time using only a physical heating law, without measured temperature data.

The model represents water being heated in a kettle or pot while losing heat to the surrounding room. It learns directly from the governing physics equation rather than relying on experimental temperature measurements.

The project compares physics-informed learning with traditional example-based learning and evaluates prediction accuracy, model size, computational performance and physical reliability.

### Research Question

**Can a physics-informed machine learning model accurately predict how water temperature changes over time using only the law of heating with heat loss to the surrounding room, without measured data?**

## 2. Physics Law

The heating process is described by:

\[
\frac{dT}{dt}=\frac{P}{mc}-k(T-T_{room})
\]

Where:

- **T:** Water temperature (°C)
- **P:** Heater power (W)
- **m:** Water mass (kg)
- **c:** Specific heat capacity of water
- **k:** Heat-loss coefficient
- **T_room:** Surrounding room temperature (°C)

The first part of the equation represents heat supplied by the heater, while the second represents heat lost to the surroundings.

### Table 1: Parameters Used in the Water-Heating Simulation

| Parameter | Value | Unit | Source |
|---|---:|---|---|
| Heater power (P) | 2000 | W | Assumed typical electric kettle power |
| Water mass (m) | 1.0 | kg | Assumed equivalent to approximately 1 litre |
| Specific heat capacity (c) | 4186 | J/(kg·°C) | Standard physical property of water |
| Heat-loss coefficient (k) | 0.002 | s⁻¹ | Assumed for simulation |
| Room temperature (T_room) | 20 | °C | Assumed room condition |
| Initial temperature (T_start) | 20 | °C | Assumed starting condition |
| Simulation duration (t_end) | 600 | seconds | Selected experimental range |

The simulation begins at 20°C and runs for 600 seconds.

## 3. Experimental Methodology

The project was completed through five capstone experiments.

### Capstone 1: Physics Law and Answer Sheet

An exact mathematical formula and SciPy's numerical solver were used to calculate reference temperatures.

The two methods were compared to verify that they produced consistent results.

**Figure 1: Comparison of the Exact Mathematical Formula and Numerical Solver**

<img width="944" height="484" alt="image" src="https://github.com/user-attachments/assets/d55de2b1-8bac-40e5-bcd4-6471990c3178" />


### Capstone 2: Training the PINN

A physics-informed neural network was trained using the heating equation without measured temperature data.

The model uses:
- One input: Time
- One output: Water temperature
- Two hidden layers with 32 neurons each
- 1,153 trainable parameters
- 200 physics-checking points
- 3,000 training steps
- Adam optimisation

The trained model achieved a maximum temperature error of **0.03157°C**, passing the predefined success criterion of 0.5°C.

**Figure 2: PINN Training with 200 Checking Points and 3,000 Training Steps**

<img width="944" height="455" alt="image" src="https://github.com/user-attachments/assets/6c948e8c-e1ce-4e9d-b0b3-1b4a17c47ed5" />


A second experiment used only three checking points. The maximum error increased to **3.888°C**, causing the model to fail the accuracy test.

**Figure 3: PINN Training with Three Checking Points**

<img width="944" height="313" alt="image" src="https://github.com/user-attachments/assets/639ae5b9-8845-456d-a6ca-9699f1f55ffa" />


### Capstone 3: Model Comparison and Compression

The PINN was compared against an example-based neural network trained using simulated temperature examples.

The example learner was trained using 4, 8, 16, 32 and 64 examples with artificial noise.

### Table 2: Model Comparison

| Model | Examples | Biggest Error (°C) | Size (Parameters) |
|---|---:|---:|---:|
| Learns from the law | 0 | **0.03157** | 1,153 |
| Learns from examples | 4 | 4.351 | 1,153 |
| Learns from examples | 8 | 3.18 | 1,153 |
| Learns from examples | 16 | 2.231 | 1,153 |
| Learns from examples | 32 | 1.866 | 1,153 |
| Learns from examples | 64 | 1.538 | 1,153 |

The law learner achieved a maximum error of **0.03157°C**, while the example learner trained with 64 examples achieved **1.538°C**.

**Figure 4: Maximum Prediction Error Against Number of Training Examples**

<img width="944" height="463" alt="image" src="https://github.com/user-attachments/assets/1dc571f4-3263-4456-89b9-8fc69d573368" />


An outside-the-range test was also conducted at 360 seconds.

- Law learner error: **0.02077°C**
- Example learner error: **5.745°C**

**Figure 5: Outside-the-Range Test at 360 Seconds**

<img width="944" height="396" alt="image" src="https://github.com/user-attachments/assets/48cf8b58-fe81-48a8-9fd0-b4df15c6f768" />


The model was then reduced in size to investigate whether a smaller network could maintain acceptable accuracy.

### Table 3: Model Size Reduction and Success Test Results

| Width | Parameters | Bits per Parameter | Size (Bytes) | Temperature at Check Time (°C) | Success Test |
|---:|---:|---:|---:|---:|---|
| 32 | 1,153 | 32 | 4,612 | 127.8 | PASSED |
| 16 | 321 | 32 | 1,284 | 127.8 | PASSED |
| 8 | 97 | 32 | 388 | 127.8 | PASSED |
| 4 | 33 | 32 | 132 | 127.8 | PASSED |
| 2 | 13 | 32 | 52 | 127.8 | PASSED |
| 2 | 13 | 16 | 26 | 127.8 | PASSED |
| **2** | **13** | **8** | **13** | **127.8** | **PASSED** |
| 2 | 13 | 4 | 6 | 128.4 | NOT YET |

The smallest successful model contained **13 parameters using 8-bit precision**, requiring approximately 13 bytes for parameter storage.

### Capstone 4: Reliability Checks

Three tests were performed to evaluate the reliability of the PINN.

1. **New time points:** Tested prediction accuracy at 1,000 additional points.
2. **Physical condition:** Checked whether the predicted heating rate remained non-negative.
3. **Wrong-law test:** Increased heater power by 20% to investigate the effect of an incorrect assumption.

### Table 4: Model Reliability Checks and Results

| Check | What Was Tested? | Result | What It Means |
|---|---|---|---|
| **1. New time points** | Accuracy at 1,000 additional points | Original error: 0.03169°C; new-point error: 0.03178°C | Model maintains similar accuracy at new times |
| **2. Increasing temperature** | Predicted heating rate at 2,000 points | **100% passed** | Model follows the expected increasing-temperature behaviour within numerical tolerance |
| **3. Wrong-law test** | Heater power increased by 20% | 127.8°C vs 149.3°C at 300 seconds; difference approximately 21.6°C | Incorrect assumptions can produce inaccurate predictions despite low training loss |

**Figure 6: Error at the Original 200 Points Compared with 1,000 New Checking Points**

<img width="944" height="422" alt="image" src="https://github.com/user-attachments/assets/71b25b6c-54a8-40a9-a9af-35a63495b7dd" />


**Figure 7: PINN Physical-Condition Check for Increasing Water Temperature**

<img width="944" height="411" alt="image" src="https://github.com/user-attachments/assets/e7a4ec19-3726-45ca-8f8a-03654d42a158" />


The physical-condition test achieved a **100% pass rate at 2,000 tested points**.

**Figure 8: Effect of a 20% Heater Power Increase on PINN Temperature Predictions**

<img width="944" height="426" alt="image" src="https://github.com/user-attachments/assets/616c842b-142d-4137-a1e4-1e10778d09cf" />


At 300 seconds, the original and modified models differed by approximately **21.6°C**, despite achieving similar training losses.

### Capstone 5: Language Model Comparison

The PINN was compared with Llama 3.2 1B, a language model run locally using Ollama.

The language model was asked the same numerical water-heating question three times and produced the following answers:

- 20.6°C
- 21.98°C
- 306°C

The responses varied considerably, demonstrating that a general-purpose language model may not reliably perform specialised numerical calculations.

**Figure 9: PINN Model Compared with the Language Model**

<img width="944" height="408" alt="image" src="https://github.com/user-attachments/assets/9db69ad2-e4bd-4b2b-ba93-ac17cec50ae6" />


## 4. Summary of Results

### Table 5: Summary of Experimental Results

*A potentially unsafe link has been removed*

The main findings were:

- The PINN accurately reproduced the simplified heating equation without measured training data.
- The law learner outperformed the example-based model in the reported experiments.
- The model maintained similar accuracy at new checking points.
- The physical-condition check achieved a 100% pass rate.
- Model compression reduced parameter storage significantly.
- Incorrect physical assumptions could still produce inaccurate predictions despite low training loss.

## 5. Technologies Used

- Python
- JAX
- NumPy
- SciPy
- Matplotlib
- Ollama
- Llama 3.2 1B

## 6. How to Run the Project

The experiments were developed using Python notebooks.

To reproduce the results:

1. Download or clone this repository.
2. Install the Python dependencies listed in `requirements.txt`.
3. Open the capstone notebooks in a compatible Python environment.
4. Run the setup cells and experiments in their original order.
5. Compare the generated results with the figures and tables provided.

The Ollama experiment additionally requires Ollama and the corresponding Llama 3.2 model to be installed.

## 7. Limitations

The heating equation represents a simplified physical system.

It assumes constant heater power, uniform water temperature and a fixed heat-loss coefficient.

The model does not account for boiling, evaporation or changes in heating efficiency. Therefore, predicted temperatures above approximately 100°C do not represent ordinary liquid water boiling in an open kettle at atmospheric pressure.

The experimental results demonstrate accuracy against the selected mathematical law rather than validation against real-world temperature measurements.

## 8. Future Improvements

Future work could include:

- Extending the heating equation to model boiling and evaporation.
- Validating predictions using real temperature measurements.
- Testing different heater powers and water quantities.
- Investigating deployment of compressed models on edge devices.

## 9. AI Tools Used


The original project idea was developed independently, with AI assistance used to refine the approach and bring the different parts of the project together.
Microsoft Copilot was used to support understanding of the physics equation, Python code, experimental results, troubleshooting and report documentation. AI-generated explanations were reviewed against the experimental outputs to ensure accuracy.
Ollama was used to run Llama 3.2 locally for the language-model comparison.
However, I remained responsible for running the experiments, checking the results and ensuring that the final report accurately represented my completed work.


## 10. Project Documentation

The repository contains the Python implementation, experimental results, figures, tables and supporting documentation for the water-heating capstone project.

The experiments demonstrate how a small physics-informed neural network can learn from a physical law and accurately reproduce its mathematical behaviour without measured temperature training data.
