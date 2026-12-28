# SYK Futurestic AI

A mobile-first cinematic AI video studio and prompt director.

## Current features
- Cinematic scene director and realism-focused prompt builder
- Local shot list saved in this browser
- Secure video generation through GitHub Actions and Agnes Video 2.5 Flash
- Text-to-video at 720P, 5/8/10/12 seconds
- Optional image-to-video using a publicly accessible HTTPS first-frame image URL
- Completed MP4 is uploaded as a GitHub Actions artifact for 7 days

## Generate a video
1. Open the GitHub Pages app.
2. Write a scene and tap **Build cinematic prompt**.
3. Tap **Generate video**. The prompt is copied and the secure GitHub Actions workflow opens.
4. Tap **Run workflow**, paste the prompt, choose duration and aspect ratio, and select **Yes - verified $0** only after confirming the Agnes dashboard shows a $0 price for your account. Otherwise leave the default and the workflow stops safely.
5. Wait for the workflow to finish successfully.
6. Open the run and download the `SYK-Futurestic-AI-Video` artifact ZIP. Extract the MP4 on your phone.

## Security
- The Agnes key must exist only as the GitHub Actions repository secret named `AGNES_API_KEY`.
- Never put the key in HTML, JavaScript, commits, screenshots, or chat.
- The workflow never prints the key.
- The workflow uses the Flash model only; it does not silently fall back to a paid model.

## Important free-tier and cost limits
Agnes model availability, promotional pricing, rate limits, and quotas can change. The Flash video model is documented as 720P and may be offered at a promotional $0 rate, but confirm the current status in the Agnes dashboard before use. This project does not promise unlimited video generation. If Agnes returns a payment/billing error, the workflow stops; it will not spend money or switch to the paid 2.5 model.

## Technical notes
- API: `https://apihub.agnes-ai.com/v1/videos`
- Model: `agnes-video-2.5-flash`
- Result polling uses `video_id` and `model_name`.
- GitHub Actions artifacts are retained for 7 days.
- GitHub Pages itself cannot securely run private server-side API requests; the workflow is the protected generation runner.
