# Face Beauty Score

[Live demo · English](https://face-card-preview.onrender.com/?lang=en) · [Live demo · Persian](https://face-card-preview.onrender.com/?lang=fa) · [Portfolio](./README.md)

I built Face Beauty Score to explore what it takes to ship a computer vision model as an interactive web application. The site supports portrait upload and cropping, an analysis queue, a numeric result and a facial landmark breakdown, plus a mobile-friendly interface in English and Persian.

## How it works

1. **Validate the image.** The FastAPI backend streams uploads with size and time limits, validates image dimensions, and checks for conditions such as multiple faces, a face that is too small, and severe blur.
2. **Run inference.** MediaPipe locates the face. The service crops and preprocesses it, then runs a pretrained ResNet-50 with ONNX Runtime on the server CPU. It averages predictions from the original and horizontally flipped crops.
3. **Present the result.** A separate display mapping transforms the model score. The detail panel uses landmark geometry. Its displayed figures are adjusted to align with the overall score.
4. **Handle concurrent requests.** A bounded queue limits active work and reports the request state to the browser. The service uses a warmed subprocess and explicit timeouts.

## What I built

- React interface with cropping, progress feedback, photo comparison, and shareable results.
- FastAPI integration, input checks, model execution, queueing, and error handling.
- Google sign-in, usage limits, gallery, and administration features in the application.
- Docker packaging, a Linux VPS deployment, and the current Render preview.

## Verification and limits

I tested the deployed preview by uploading a sample portrait in Chrome and observing a completed result. That test verifies the upload-to-result path for the sample. The preview runs on a free Render instance, so it can sleep between visits. Durable accounts and gallery storage on that instance have not been verified.

The pretrained weights come from a [research model based on SCUT-FBP5500](https://huggingface.co/evanlyhf/scut-fbp5500-beauty). The result reflects labels learned from a subjective dataset. The display mapping is a product choice, and the landmark figures are approximate. See the [dataset source and its research-use terms](https://github.com/HCIILAB/SCUT-FBP5500-Database-Release).

The implementation repository is private. This case study and the live demo are the public entry points.
