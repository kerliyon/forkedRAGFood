# RAG-Food: Local AI-Powered Food Knowledge System

**Example Questions:**
- "Tell me about Filipino dishes"
- "What is Adobo?"
- "Describe healthy breakfast options"
- "What makes Sushi special?"

## Requirements

### Prerequisites
- Python 3.13+
- Ollama (running locally)
- 2 GB+ free disk space

```
## Food Dataset

The system includes 15 food items:
- **Filipino dishes**: Adobo, Sinigang, Leche Flan, Lumpiang Shanghai, Kare-Kare
- **International**: Pasta Carbonara, Sushi, Tacos al Pastor, Tikka Masala, Ratatouille
- **Healthy options**: Quinoa salad, Kale smoothie, Grilled salmon, Chickpea salad, Oatmeal

## Technologies Used

- **ChromaDB**: Vector database for embeddings
- **Ollama**: Local LLM inference engine
- **mxbai-embed-large**: Embedding model (334M parameters)
- **llama3.2**: Language model (3.2B parameters)
- **Python**: Core programming language

## Troubleshooting

**Nothing happens when I run the script**
- Make sure Ollama is running: `ollama serve`
- Check Python version: `python --version` (needs 3.13+)
- Verify models are installed: `ollama list`

**Ollama not running error**
- Start Ollama: `ollama serve` in a separate terminal
- Test connection: `curl http://localhost:11434/api/tags`

**Import errors**
- Reinstall dependencies: `pip install -r requirements.txt --force-reinstall`

## Performance

- First run initializes the vector database (may take time for embedding)
- Subsequent runs reuse stored embeddings (much faster)
- Embedding takes 2-5 seconds per document
- LLM generation takes 10-30 seconds per response

## License

Open source, available for learning and experimentation.

