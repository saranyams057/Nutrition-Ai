 🧠 AI Nutrition Coach-GenAI-Powered Image-Based Web Application


### 📸 Project Overview

The **AI Nutrition Coach** is a Generative AI-powered web application that analyzes food images to estimate calorie content and provide detailed nutritional insights.
By integrating **IBM watsonx.ai’s Llama 4 Maverick 17B 128E Instruct FP8 model** with a **Flask web interface**, the app combines **visual recognition** and **natural language reasoning** to deliver instant dietary analysis and personalized health evaluations.

---

### ✨ Key Features

* 🍽️ Upload a food image to receive an AI-generated nutritional assessment
* 🔢 Automatic calorie estimation with portion size breakdown
* 🧬 Nutrient analysis: protein, carbs, fats, vitamins, and minerals
* 💬 Personalized health evaluation and diet recommendation
* ⚡ Powered by **IBM watsonx.ai** (Llama 4 Maverick 17B 128E FP8)
* 🌐 Simple and user-friendly **Flask web interface**

---

### 🧩 Tech Stack

| Layer         | Technologies                                            |
| ------------- | ------------------------------------------------------- |
| **Frontend**  | HTML, CSS (Jinja templates)                             |
| **Backend**   | Python, Flask                                           |
| **AI Model**  | IBM watsonx.ai — Llama 4 Maverick 17B 128E Instruct FP8 |
| **Libraries** | ibm-watsonx-ai, Pillow, Requests, Flask                 |
| **Tools**     | PyCharm IDE, IBM Cloud, GitHub                          |

---

### ⚙️ Installation and Setup

#### 1️⃣ Clone the Repository

```bash
git clone https://github.com/<your-username>/ai-nutrition-coach.git
cd ai-nutrition-coach
```

#### 2️⃣ Create a Virtual Environment

```bash
python -m venv venv
venv\Scripts\activate      # (Windows)
# or
source venv/bin/activate   # (Mac/Linux)
```

#### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

#### 4️⃣ Configure Environment Variables

Create a file named **`.env`** in your project root and add:

```
IBM_API_KEY=your_ibm_api_key_here
IBM_URL=https://us-south.ml.cloud.ibm.com
```

#### 5️⃣ Run the Application

```bash
python app.py
```

Then open your browser and navigate to:
👉 [http://127.0.0.1:5000/](http://127.0.0.1:5000/)

---

### 🧠 How It Works

1. The user uploads a **food image** via the Flask web interface.
2. The image is **encoded to Base64** and sent to **IBM watsonx.ai’s Llama 4 Maverick model**.
3. The AI model interprets the food items, estimates **calories**, and provides a **nutritional breakdown**.
4. The response is formatted and displayed on the webpage in a structured report.

---

### 🧾 Example Output

**Sample Input:**
Image of a plate containing rice, chicken, and salad.

**AI Response (formatted):**

```
1. Identification:
   • Rice
   • Grilled Chicken
   • Salad (Lettuce, Tomato, Cucumber)

2. Portion Size & Calorie Estimation:
   • Rice: 1 cup, 200 calories
   • Grilled Chicken: 150g, 250 calories
   • Salad: 1 bowl, 50 calories
   → Total Calories: ~500 kcal

3. Nutrient Breakdown:
   • Protein: Chicken (32g)
   • Carbs: Rice (45g)
   • Fats: Chicken (10g), Dressing (5g)
```

---

### 🚀 Future Enhancements

* 📊 Real-time nutrition database integration
* 🍱 Personalized meal planning based on dietary goals
* 📱 Mobile-friendly responsive interface
* 🧾 Save meal history and track calorie intake

---

### 🏁 Conclusion

This project demonstrates how cutting-edge **multimodal AI models** can simplify complex tasks like calorie estimation and nutrition assessment.


