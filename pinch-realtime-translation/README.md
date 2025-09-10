# Pinch Realtime Translation

This demo creates a web browser-accessible application that captures audio input from users through WebRTC, processes it through the Pinch translation service for live voice translation (defaulting from English to Spanish with a female voice), and streams the translated audio back to the browser in real-time. 


## Get started

First make sure to update your credentials
```bash
cp env.example .env # and add your credentials
```

And run the application with:
```bash
uv sync
uv run python ...
```

Once the app is running, the demo can be accessed in your brower, here: `http://localhost:7860/`
