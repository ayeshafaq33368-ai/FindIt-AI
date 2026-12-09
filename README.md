# FindIt-AI
AI-powered University Lost and Found System using Google Gemini
🔍 FindIt AI – AI-Powered University Lost & Found System

FindIt AI is an AI-powered lost and found system designed to help university students identify and recover their lost belongings using image recognition and intelligent visual comparison.

The project uses Google's Gemini AI to analyze uploaded item photographs, identify their visual characteristics, and compare lost and found items to suggest potential matches.

🎯 Problem Statement

Students frequently lose personal belongings such as water bottles, mobile phones, bags, keys and other accessories on university campuses.

Traditional lost-and-found systems rely on manual descriptions and searching, making it difficult to identify matching items.

FindIt AI aims to make this process easier, faster and smarter using Artificial Intelligence.

💡 Our Solution

FindIt AI uses Gemini's image understanding capabilities to:

Recognize objects from uploaded photographs.
Identify object colors, materials and distinguishing features.
Generate detailed visual descriptions.
Compare lost and found item photographs.
Identify similarities and differences.
Generate a potential matching score and explanation.
✨ Key Features
1. AI Image Recognition

Upload an item photograph and Gemini identifies:

Object name
Main color
Material
Brand (if visible)
Distinguishing features
Detailed visual description
2. Intelligent Item Comparison

Upload two photographs:

First photograph: Lost item.
Second photograph: Found item.

Gemini compares both photographs and identifies visual similarities and differences.

3. Potential Match Scoring

The system generates a score from 0 to 100 to indicate the visual similarity between two items.

Note: This score is an AI-generated similarity estimate, not a verified probability that the objects belong to the same person.

4. Match Explanation

The system provides:

Potential match status
Similarities
Differences
Reasoning
Recommendation for manual verification
🛠️ Technologies Used
Technology	Purpose
Python	Main programming language
Google Gemini API	AI image recognition and comparison
Google Colab	Development and testing environment
Google GenAI SDK	Gemini API integration
Pillow (PIL)	Image processing
GitHub	Source code management and project submission
⚙️ How It Works
The user uploads a photograph of a lost item.
Gemini analyzes the photograph and generates a description.
The user uploads a photograph of a found item.
Gemini analyzes and compares both photographs.
FindIt AI generates a potential similarity score.
The system displays similarities, differences and a matching explanation.
The user can manually verify the potential match.
🚀 Getting Started
Requirements
Google account
Google Colab
Google AI Studio API key
Internet connection
Step 1: Open the Notebook

Open the project notebook in Google Colab.

Step 2: Install Dependencies

Run the following command in a Colab code cell:

python
!pip install -q google-genai pillow

Step 3: Configure Gemini API Key
Create an API key through Google AI Studio.
Open the Secrets section in Google Colab.
Add a secret named GEMINI_API_KEY.
Paste your API key into its value field.
Enable notebook access.
Step 4: Connect to Gemini
python
from google import genai
from google.colab import userdata

api_key = userdata.get("GEMINI_API_KEY")

client = genai.Client(api_key=api_key)

print("Gemini connected successfully!")

Step 5: Run the Notebook

Execute the notebook cells in order and upload item photographs when requested.

🧪 Testing

The prototype has been tested with sample
