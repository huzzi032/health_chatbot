# Health Chatbot 🏥💬

An AI-powered health information chatbot that provides general health guidance while maintaining safety boundaries and encouraging professional medical consultation for serious concerns.

## 📋 Project Overview

This health chatbot is designed to provide basic health information and general wellness guidance while maintaining strict ethical boundaries. It uses OpenAI's GPT-3.5-turbo model to deliver helpful, safe, and responsible health-related conversations.

## ✨ Features

- **Safe Health Information**: Provides general health guidance without medical diagnoses
- **Ethical Boundaries**: Refuses to give medical prescriptions or emergency instructions
- **Professional Referral**: Directs users to consult healthcare professionals for serious concerns
- **Interactive Chat**: Simple command-line interface for easy interaction
- **Responsible AI**: Built with safety-first approach for health-related queries

## 🚀 Getting Started

### Prerequisites

- Python 3.7 or higher
- OpenAI API key
- Required Python packages (see installation section)

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/huzzi032/health_chatbot.git
   cd health_chatbot
   ```

2. **Install required packages**:
   ```bash
   pip install openai python-dotenv
   ```

3. **Set up your OpenAI API key**:
   - Get an API key from [OpenAI](https://platform.openai.com/api-keys)
   - Replace `"YOUR_API_KEY"` in the notebook with your actual API key
   - Or set it as an environment variable for better security

### Usage

1. **Open the Jupyter notebook**:
   ```bash
   jupyter notebook Task4_HealthChatBot.ipynb
   ```

2. **Run the cells in order**:
   - Cell 1: Install dependencies
   - Cell 2: Set your OpenAI API key
   - Cell 3: Initialize the chatbot system
   - Cell 4: Start the interactive chat session

3. **Interact with the chatbot**:
   - Type your health-related questions
   - Type "exit" to end the conversation

## 🛠️ Technologies Used

- **Python 3.x**
- **OpenAI API** - GPT-3.5-turbo model for natural language processing
- **python-dotenv** - Environment variable management
- **Jupyter Notebook** - Interactive development environment

## 🔒 Safety Features

The chatbot is designed with several safety measures:

### What it DOES:
- ✅ Provides general health information
- ✅ Offers wellness tips and lifestyle advice
- ✅ Explains basic health concepts
- ✅ Encourages healthy habits

### What it DOES NOT do:
- ❌ Provide medical diagnoses
- ❌ Prescribe medications or dosages
- ❌ Give emergency medical instructions
- ❌ Replace professional medical advice

### Safety Prompt
The system uses a carefully crafted prompt that ensures:
- Friendly and helpful responses
- Clear boundaries on medical advice
- Automatic referral to healthcare professionals for serious queries

## 💡 Example Interactions

```
You: What are some tips for better sleep?
Chatbot: Here are some general tips for better sleep:
- Maintain a consistent sleep schedule
- Create a relaxing bedtime routine
- Keep your bedroom cool and dark
- Avoid caffeine late in the day
- Limit screen time before bed

You: I have severe chest pain
Chatbot: I am not able to give medical advice. Please consult a doctor immediately or contact emergency services.
```

## 📁 Project Structure

```
health_chatbot/
│
├── Task4_HealthChatBot.ipynb    # Main chatbot notebook
├── README.md                    # Project documentation
└── .gitignore                   # Git ignore file
```

## ⚙️ Configuration

### Environment Variables (Recommended)
For better security, use environment variables:

```python
# Create a .env file with:
OPENAI_API_KEY=your_actual_api_key_here
```

### API Key Setup
```python
import os
from dotenv import load_dotenv

load_dotenv()
client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
```

## 🔄 How It Works

1. **System Prompt**: Defines the chatbot's role and limitations
2. **User Input**: Receives questions through command-line interface
3. **API Call**: Sends query to OpenAI's GPT-3.5-turbo model
4. **Response Processing**: Returns safe, helpful health information
5. **Continuous Loop**: Maintains conversation until user types "exit"

## 🚨 Important Disclaimers

- This chatbot is for **informational purposes only**
- It is **NOT a substitute** for professional medical advice
- Always consult healthcare professionals for medical concerns
- In emergencies, contact your local emergency services immediately

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. Make sure to:
- Maintain the safety-first approach
- Test any changes thoroughly
- Update documentation as needed

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👥 Author

Created as part of an AI/ML internship project (Task 4).

## 📞 Support

For questions or issues:
- Create an issue on GitHub
- Ensure you're following the setup instructions correctly
- Check that your OpenAI API key is valid and has sufficient credits

## 🔮 Future Enhancements

Potential improvements could include:
- Web interface using Flask/Streamlit
- Conversation history storage
- Multi-language support
- Integration with health databases
- Voice interaction capabilities

---

*Remember: This chatbot provides general health information only. For medical advice, diagnosis, or treatment, please consult qualified healthcare professionals.*