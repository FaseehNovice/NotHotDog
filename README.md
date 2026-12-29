# Not Hot Dog

A small Flask web app that tells you whether a photo shows a hot dog. It is inspired by the app from *Silicon Valley*. You upload an image and it is classified by a model hosted on the Hugging Face Inference API.

## Setup

```bash
pip install flask requests python-dotenv
```

Create a `.env` file next to `web.py`:

```
HUGGING_FACE_API_URL=https://api-inference.huggingface.co/models/<hot-dog-model>
HUGGING_FACE_API_KEY=<your token>
```

## Running

```bash
python web.py
```

Open http://localhost:81, pick an image and press **submit**. The app returns the model's labels and scores as JSON.
