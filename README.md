# FlightAI Assistant ✈️

A conversational AI assistant for managing airline ticket prices, built with Gradio and powered by NVIDIA's QWEN model. The assistant can retrieve and update ticket prices for various destinations using function calling capabilities.

## Features

- **Get Ticket Prices**: Query current ticket prices for any destination
- **Set Ticket Prices**: Update ticket prices for destinations dynamically
- **Database Integration**: Uses SQLite for persistent storage of ticket prices
- **Multiple Tool Support**: Handles both get and set operations seamlessly
- **User-Friendly Interface**: Beautiful Gradio chat interface
- **Pre-loaded Data**: Comes with sample prices for 60+ Indian cities

## Screenshots

The assistant provides a clean, dark-themed chat interface where users can:
- Ask about ticket prices: "What's the price to nagpur?"
- Update prices: "Set the price to mumbai to ₹1200"
- Get information: "How much does it cost to go to delhi?"

### Main Interface

![FlightAI Assistant Interface](screenshots/main_interface.png)

*The main chat interface with example queries*

### Conversation Example

![Conversation Example](screenshots/conversation_example.png)

*Example conversation showing price queries and updates*

## Prerequisites

- Python 3.8 or higher
- NVIDIA API key (get one from [NVIDIA AI Foundation](https://build.nvidia.com/))

## Installation

1. Clone this repository:
```bash
git clone <your-repo-url>
cd Airline_assistat_kartik
```

2. Install the required dependencies:
```bash
pip install -r requirements.txt
```

3. Create a `.env` file in the project directory:
```bash
cp .env.example .env
```

4. Add your NVIDIA API key to the `.env` file:
```
NVIDIA_API_KEY=your_api_key_here
```

## Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook Airline_assistant.ipynb
```

2. Run all cells to:
   - Set up the database
   - Initialize sample ticket prices
   - Launch the Gradio interface

3. The interface will open in your browser at `http://127.0.0.1:7860`

## Example Queries

- "What's the price to nagpur?"
- "Set the price to mumbai to ₹1200"
- "How much does it cost to go to delhi?"
- "Update pune price to ₹1500"
- "Tell me the price for mumbai and pune"

## Project Structure

```
Airline_assistat_kartik/
├── Airline_assistant.ipynb  # Main notebook with the assistant code
├── prices.db                 # SQLite database (created on first run)
├── requirements.txt          # Python dependencies
├── .env.example             # Example environment variables
├── .gitignore               # Git ignore rules
├── screenshots/             # Screenshot images
│   ├── main_interface.png
│   └── conversation_example.png
└── README.md                # This file
```

## How It Works

1. **Database Setup**: The notebook creates a SQLite database (`prices.db`) with a `prices` table to store city-price pairs.

2. **Function Calling**: The assistant uses NVIDIA's QWEN model with function calling capabilities:
   - `get_ticket_price`: Retrieves price for a destination
   - `set_ticket_price`: Updates or sets price for a destination

3. **Tool Handling**: The system handles multiple tool calls in sequence, allowing the LLM to make multiple database operations in a single conversation turn.

4. **Gradio Interface**: Provides a user-friendly chat interface that handles the conversation flow and displays responses.

## Technologies Used

- **Gradio**: Web interface framework
- **OpenAI SDK**: For API communication (NVIDIA-compatible)
- **SQLite3**: Database for price storage
- **python-dotenv**: Environment variable management
- **NVIDIA QWEN Model**: Large language model for natural language understanding

## Notes

- The database file (`prices.db`) is created automatically on first run
- Prices are stored in lowercase city names
- The assistant comes pre-loaded with sample prices for 60+ Indian cities
- All prices are in Indian Rupees (₹)

## License

This project is part of the LLM Engineering course community contributions.

## Author

Kartik
