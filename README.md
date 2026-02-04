## MaskGCT Docker: Zero-Shot Text-to-Speech Voice Cloning as a Service

### Overview

**[MaskGCT](https://maskgct.github.io/)** is a high quality, consistent, and easy to use model for text-to-speech (TTS) with the ability to clone voices in inference using a voice clip ~5-10 seconds long.

Unlike models built on an autoregressive / diffusion decoder architecture, MaskGCT does not require clean voice samples or use a denoising processes to generate outputs. As a result it is able to preserve the microphone dynamics, tone, and overall ambiance of the voice sample. Rather than erroneously matching features like room dynamics or environment noise, failing to clone the provided voice sample, MaskGCT is far less sensitive and reliably matches inputs.

MaskGCT was not released in a Docker container or designed to run as a service on the local network. I've provided a container to encapsulate it, making it accessible on the local network via API.

### Features

It works. The official MaskGCT repo has unresolved dependency issues and does not install. Commands executed in this Dockerfile resolve those errors. An API is also exposed and set to listen on all network interfaces.

For ease of use, Docker containers built from this project include the services below.
- [MaskGCT Gradio App & API](https://github.com/open-mmlab/Amphion/blob/main/models/tts/maskgct/gradio_demo.py): Landing page with GUI to test new voices, modified to listen on all network interfaces.
- [File Browser](https://github.com/filebrowser/filebrowser): Dropbox-like file explorer to explore TTS outputs and edit project files using a built-in text editor with syntax highlighting
- [ShellInABox](https://github.com/shellinabox/shellinabox): Web based shell for interacting with the container.

### Installation

Clone this repository and navigate to the project directory.

```
git clone https://github.com/treynorman/MaskGCT-Docker
cd "MaskGCT-Docker"
```

Run the docker commands below to build a container using the included Dockerfile. The resulting image will be named `Amphion/mask-gct`. The contianer will be named `mask-gct`.

```
docker build -t Amphion/mask-gct .
docker run --runtime=nvidia --privileged --cap-add=ALL --name mask-gct -p 2121:2121 -p 2222:4200 -p 7860:7860 -d Amphion/mask-gct
```

### Usage

MaskGCT requires very short audio clips and performs best with clips in the 5 to 10 sec range. Longer clips often perform worse, surprisingly. For cloning, try to use voice samples with a diverse set of phonemes and voice intonation that matches your desired output. MaskGCT is not picky about background noise, stereo WAV files, or WAV file sample rates like similar models.

If you do not have success with short voice clips, samples up to 30s long may yield results. However, this is non-standard use and not recommended by the researchers. It's simply what I've found works as a last resort through experience.

Timesteps below 95 are not recommended.

**Ports for each service:**
- 7860 - [MaskGCT Gradio App & API](https://github.com/open-mmlab/Amphion/blob/main/models/tts/maskgct/gradio_demo.py)
- 2121 - [File Browser](https://github.com/filebrowser/filebrowser) (user: admin, password: admin)
- 2222 - [ShellInABox](https://github.com/shellinabox/shellinabox) (requires https, user: root, password: password)

**Python example for API usage:**

```
from gradio_client import Client, handle_file

client = Client(<host-IP-address>:7860)
result = client.predict(
        prompt_wav=handle_file(<path-to-voice-sample.wav>),
        target_text="Hey there, it's your computer, and I just wanted you to know you're great",
        target_len=-1,
        n_timesteps=100,
        api_name="/inference"
)
```

### Disclaimer

This framework has not been tested for security. It's meant to be used on a local network. Do not expose it to the internet unless you know what you're doing.
