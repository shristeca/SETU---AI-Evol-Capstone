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

*A potentially unsafe link has been removed*

The simulation begins at 20°C and runs for 600 seconds.

## 3. Experimental Methodology

The project was completed through five capstone experiments.

### Capstone 1: Physics Law and Answer Sheet

An exact mathematical formula and SciPy's numerical solver were used to calculate reference temperatures.

The two methods were compared to verify that they produced consistent results.

**Figure 1: Comparison of the Exact Mathematical Formula and Numerical Solver**

*A potentially unsafe link has been removed*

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

*A potentially unsafe link has been removed*

A second experiment used only three checking points. The maximum error increased to **3.888°C**, causing the model to fail the accuracy test.

**Figure 3: PINN Training with Three Checking Points**

*A potentially unsafe link has been removed*

### Capstone 3: Model Comparison and Compression

The PINN was compared against an example-based neural network trained using simulated temperature examples.

The example learner was trained using 4, 8, 16, 32 and 64 examples with artificial noise.

### Table 2: Model Comparison

*A potentially unsafe link has been removed*

The law learner achieved a maximum error of **0.03157°C**, while the example learner trained with 64 examples achieved **1.538°C**.

**Figure 4: Maximum Prediction Error Against Number of Training Examples**

*A potentially unsafe link has been removed*

An outside-the-range test was also conducted at 360 seconds.

- Law learner error: **0.02077°C**
- Example learner error: **5.745°C**

**Figure 5: Outside-the-Range Test at 360 Seconds**

*A potentially unsafe link has been removed*

The model was then reduced in size to investigate whether a smaller network could maintain acceptable accuracy.

### Table 3: Model Size Reduction and Success Test Results

*A potentially unsafe link has been removed*

The smallest successful model contained **13 parameters using 8-bit precision**, requiring approximately 13 bytes for parameter storage.

### Capstone 4: Reliability Checks

Three tests were performed to evaluate the reliability of the PINN.

1. **New time points:** Tested prediction accuracy at 1,000 additional points.
2. **Physical condition:** Checked whether the predicted heating rate remained non-negative.
3. **Wrong-law test:** Increased heater power by 20% to investigate the effect of an incorrect assumption.

### Table 4: Model Reliability Checks and Results

*A potentially unsafe link has been removed*

**Figure 6: Error at the Original 200 Points Compared with 1,000 New Checking Points**

*A potentially unsafe link has been removed*

**Figure 7: PINN Physical-Condition Check for Increasing Water Temperature**

*A potentially unsafe link has been removed*

The physical-condition test achieved a **100% pass rate at 2,000 tested points**.

**Figure 8: Effect of a 20% Heater Power Increase on PINN Temperature Predictions**

*A potentially unsafe link has been removed*

At 300 seconds, the original and modified models differed by approximately **21.6°C**, despite achieving similar training losses.

### Capstone 5: Language Model Comparison

The PINN was compared with Llama 3.2 1B, a language model run locally using Ollama.

The language model was asked the same numerical water-heating question three times and produced the following answers:

- 20.6°C
- 21.98°C
- 306°C

The responses varied considerably, demonstrating that a general-purpose language model may not reliably perform specialised numerical calculations.

**Figure 9: PINN Model Compared with the Language Model**

*A potentially unsafe link has been removed*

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

Microsoft Copilot was used to support understanding of the physics equation, Python code, experimental results and report documentation. AI-generated explanations were reviewed against the experimental outputs.

Ollama was used to run Llama 3.2 locally for the language-model comparison.

## 10. Project Documentation

The repository contains the Python implementation, experimental results, figures, tables and supporting documentation for the water-heating capstone project.

The experiments demonstrate how a small physics-informed neural network can learn from a physical law and accurately reproduce its mathematical behaviour without measured temperature training data.
