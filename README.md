# Indian English Voice Model (TTS)

This project builds an AI voice that speaks **Indian English** in a clear, natural tone using both **male and female voices**.

We start with clean, expressive recordings from **Mozilla Common Voice** (around **7.5 hours** of open, free-to-use audio). We remove noisy and flat-sounding clips, then gently train an existing open-source voice model (**Parler-TTS**) on the best examples so it picks up a natural Indian English accent without losing its ability to speak clearly or read numbers.

## Links

- **Colab notebook:** https://colab.research.google.com/drive/1ClMzhFeZ3JNaP2M9pxJhAxcmDjrqtUit?usp=sharing
- **Dataset:** https://huggingface.co/datasets/gradient-queen/indian_language_voice

## Get Started (No Heavy Setup Needed!)

You don't need a powerful laptop or deep AI experience to jump in — everything is ready to run in your browser:

1. **Explore the voices first:** Open the [Dataset](https://huggingface.co/datasets/gradient-queen/indian_language_voice) and press play on a few clips. Hear the real Indian accents you're about to teach the model!
2. **Open the notebook:** Open the .ipynb notebook file using google colab [https://colab.research.google.com/]. Go to **Runtime** -> **Change runtime type** -> select **T4 GPU** as Hardware accelerator -> **save**
3. **Connect your token:** Click the **key icon (Secrets)** on the left sidebar, add `HF_TOKEN` (with read access to the dataset), and turn on **Notebook access**.
4. **Run and listen:** Run the cells from top to bottom. Watch the model learn step by step — and stay for the final cells where you can **hear the "before vs. after" voices** and even **talk to it through your mic**.

