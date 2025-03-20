# Step 1: Data Collection & Preparation 📊

To fine-tune the model, we need a structured dataset of **Flutter code** and **natural language descriptions**.

### 🔹 Steps:
1. **Collect existing Flutter code** from your projects.
2. **Write descriptions** explaining what each code snippet does.
3. **Structure the dataset** in a JSON format.

### 📝 Example Dataset Format:
```json
[
  {
    "instruction": "Create a gradient button with rounded corners",
    "output": "class GradientButton extends StatelessWidget {...}"
  }
]
