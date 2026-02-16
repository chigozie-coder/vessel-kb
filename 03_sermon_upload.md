# Sermon Upload and Transcription

Your sermon is the foundation of everything you create in Vessel. This guide covers all the ways to get your sermons into Vessel and what happens during transcription.

## Ways to Upload a Sermon

Vessel accepts sermons in multiple formats. Choose the method that works best for you:

### 1. Video File Upload

**Best for:** Sermons recorded on camera, video files from your church's recording system

**Supported formats:** MP4, MOV, AVI, MKV, WebM
**Maximum file size:** 2 GB

**How to upload:**
1. Go to your Dashboard
2. Click **"Upload Sermon"** or drag and drop your file
3. Enter sermon details:
   - Title (required)
   - Description (optional but recommended)
   - Date preached
   - Speaker name
   - Tags (helps with organization)
4. Choose transcription settings
5. Click **Upload**

**Benefits:**
- Vessel can extract viral video clips
- Visual cues are automatically generated
- Best for social media content creation

### 2. Audio File Upload

**Best for:** Audio-only recordings, podcasts, phone recordings

**Supported formats:** MP3, WAV, M4A, FLAC, OGG
**Maximum file size:** 2 GB

**How to upload:** Same process as video upload—just select an audio file instead.

**Benefits:**
- Smaller file size, faster upload
- Works great for newsletters, blogs, and devotionals
- Lower storage usage

### 3. Transcript Upload

**Best for:** Sermons you've already transcribed, written sermons, teaching notes

**Supported formats:** TXT, DOCX, PDF
**Minimum length:** 100 characters
**Maximum length:** 500,000 characters

**How to upload:**
1. Click **"Upload Sermon"**
2. Select **"From Transcript"** or paste text directly
3. Enter title and details
4. Click **Upload**

**Benefits:**
- Instant processing (no transcription needed)
- Zero points cost for upload
- Great if you write out your sermons

**Important:** When uploading a transcript, you won't be able to generate video clips (no video file exists). You can still create all written content like newsletters, blogs, and devotionals.

### 4. PDF Upload

**Best for:** Sermon manuscripts, teaching notes, printed materials

Upload a PDF and Vessel will extract the text automatically. Same process as transcript upload.

**Note:** PDF uploads work like transcripts—no video clips can be generated.

### 5. YouTube Import

**Best for:** Sermons already on your church's YouTube channel

**How to import:**
1. Click **"Import from YouTube"**
2. Paste the YouTube URL
3. Enter sermon details
4. Click **Import**

**Benefits:**
- No file upload needed
- Vessel downloads the video for you
- Automatic transcription begins immediately

**Note:** The YouTube video must be public or unlisted. Private videos cannot be imported.

### 6. Cloud Storage Import

**Best for:** Large files stored in cloud services

**Supported providers:**
- Google Drive
- Dropbox
- OneDrive
- Box
- iCloud Drive (limited support)

**How to import:**
1. Click **"Import from Cloud"**
2. Paste your cloud storage share link
3. Vessel converts it to a direct download
4. Enter sermon details
5. Click **Import**

**Tips for cloud links:**
- Make sure the link has "view" or "download" permissions
- For Google Drive, use "Anyone with the link" sharing
- For Dropbox, ensure the link allows downloads

---

## Understanding Transcription

Once your sermon is uploaded, Vessel transcribes it using Whisper AI—the same technology used by OpenAI. Here's what you need to know:

### What Happens During Transcription

1. **Upload phase** - Your file is uploaded to secure cloud storage
2. **Audio extraction** - If it's a video, audio is extracted
3. **AI transcription** - Whisper AI converts speech to text
4. **Analysis** - Vessel identifies themes, scripture references, and key points
5. **Completion** - Your transcript is ready to use

### Processing Time

| Sermon Length | Estimated Time |
|---------------|----------------|
| 15 minutes | 1-2 minutes |
| 30 minutes | 2-4 minutes |
| 45 minutes | 3-6 minutes |
| 60 minutes | 4-8 minutes |
| 90+ minutes | 6-12 minutes |

**Note:** Processing times vary based on server load. Pro+ tiers get priority processing.

### Whisper Models Explained

Vessel uses OpenAI's Whisper for transcription. Different models offer different trade-offs:

| Model | Accuracy | Speed | Cost | Tier Required |
|-------|----------|-------|------|---------------|
| Base | Good | Fastest | 1 pt/min | All tiers |
| Tiny | Good | Very Fast | 1 pt/min | All tiers |
| Medium | Better | Moderate | 2 pts/min | Pro+ |
| Large-v3 | Best | Slow | 2.5 pts/min | Pro+ |
| Turbo | Excellent | Fast | 2.5 pts/min | Pro+ |

**Which model should you use?**

- **Base/Tiny:** Perfect for clear audio, normal speaking pace
- **Medium:** Better for technical terms, moderate accents
- **Large-v3/Turbo:** Best for heavy accents, background noise, multiple speakers

**Cost example:** A 30-minute sermon costs:
- Base model: 30 points
- Medium model: 60 points
- Large-v3 model: 75 points

### Language Support

Whisper supports 99+ languages. When uploading, you can:

- **Auto-detect:** Let Vessel detect the language automatically
- **Specify language:** Choose from the dropdown for potentially better accuracy

**Most common languages:**
English, Spanish, French, German, Portuguese, Italian, Chinese, Japanese, Korean, Arabic, Hindi, Russian, Dutch, Polish, Turkish, Vietnamese, Thai, Indonesian, Hebrew, Greek

---

## Transcription Statuses

Watch your sermon's progress in real-time:

| Status | Meaning |
|--------|---------|
| Pending | Upload complete, waiting to process |
| Uploading | File is being transferred |
| Processing | Transcription in progress |
| Transcribing | Whisper is converting audio to text |
| Analyzing | AI is identifying themes and scriptures |
| Completed | Ready to use |
| Error | Something went wrong |

**If you see "Error":**
1. Click on the sermon to see details
2. Common causes: corrupt file, very poor audio, unsupported format
3. Try uploading again or use a different file
4. Contact support if issues persist

---

## After Transcription: What You Get

Once transcription completes, your sermon includes:

### Full Transcript
- Complete word-for-word text
- Timestamped sections
- Searchable content

### AI Analysis
- **Summary** - 2-3 sentence overview
- **Key Points** - Main themes and takeaways
- **Scripture References** - Bible verses mentioned (automatically detected)
- **Suggested Tags** - Topics for organization

### Ready-to-Use Content
Your sermon is now ready for:
- Newsletter generation
- Blog post creation
- Devotional series
- Social media posts
- Small group guides
- Video clips (if you uploaded video)
- Audiograms

---

## Tips for Better Transcription

### Audio Quality Matters

**Best practices:**
- Use a dedicated microphone if possible
- Minimize background noise (HVAC, crowd noise, music)
- Speak clearly at a moderate pace
- Position mic close to speaker

**What affects quality:**
- Echo/reverb in large rooms
- Background music during speaking
- Multiple speakers at once
- Very quiet or very loud recording

### Video Upload Tips

- Resolution doesn't affect transcription quality
- 720p or 1080p is ideal for video clips
- Remove any pre-roll or post-roll content you don't want transcribed
- Ensure audio track is clear

### Preparing Your File

**Before uploading:**
1. Check file plays correctly
2. Remove long silences or filler content
3. Trim any intro/outro music if possible
4. Ensure file isn't corrupted

### Adding Context

The more information you provide, the better Vessel understands your sermon:

- **Title:** Clear, descriptive title
- **Description:** What's the main message?
- **Date:** When was it preached?
- **Speaker:** Who delivered it?
- **Tags:** Key topics (faith, hope, love, etc.)

This context helps Vessel generate more relevant content.

---

## Storage and Retention

### How Long Are Sermons Stored?

| Plan | Minimum | Maximum | Special |
|------|---------|---------|---------|
| Free | Current | Current | Basic storage |
| Pro | 30 days | 60 days | - |
| Pro Weekly | 30 days | 60 days | - |
| Ministry | 30 days | 90 days | - |
| Ministry Plus | 60 days | Forever | Permanent archive |

### Managing Storage

- **Check usage:** Settings > Billing > Storage
- **Delete old sermons:** Frees up space immediately
- **Extend retention:** Update sermon settings to keep longer

**Storage quotas by tier:**
- Free: Basic
- Pro: 5 GB
- Ministry: 15 GB
- Ministry Plus: 50 GB

---

## Troubleshooting Upload Issues

### "Upload failed"

**Common causes:**
- File too large (max 2 GB)
- Unsupported format
- Network interruption
- Storage quota exceeded

**Solutions:**
- Check file size and format
- Try a smaller file or compress it
- Check your internet connection
- Delete old sermons to free space

### "Transcription stuck"

**If processing takes longer than expected:**
1. Wait a few more minutes (server load varies)
2. Refresh the page
3. Check the Jobs page for status
4. Contact support if stuck for 30+ minutes

### "Poor transcription quality"

**If transcript has many errors:**
- Try a higher-tier Whisper model (Medium or Large)
- Ensure audio quality is good
- Check for background noise
- Consider uploading a cleaner recording

### "Wrong language detected"

**If Vessel detected the wrong language:**
1. Delete and re-upload
2. Explicitly select the language before uploading
3. For mixed-language sermons, select the primary language

---

## Frequently Asked Questions

### Can I edit the transcript?

Yes! Click on any sermon, then "Edit Transcript." You can fix errors, add speaker labels, and make any changes needed. Edits are saved automatically.

### What if my sermon is in multiple languages?

Whisper handles mixed-language content reasonably well. For best results, select the primary language when uploading. The transcript will include both languages.

### Can I upload someone else's sermon?

Only if you have permission. Vessel is designed for your own ministry content. Uploading copyrighted content without permission may violate terms of service.

### Is my sermon data secure?

Yes. All uploads are encrypted in transit and at rest. Your sermons are stored securely and only accessible by you (and team members if you share). Vessel does not use your content to train AI models.

### Can I re-transcribe with a different model?

Yes. If you're not satisfied with transcription quality, you can re-transcribe using a higher model. Go to sermon settings and select "Re-transcribe."

### What happens to the original file?

Your original file is stored securely and can be downloaded anytime. It's used for generating video clips and audiograms.

---

## Next Steps

Now that your sermon is uploaded and transcribed:

1. **Generate content** - Create a newsletter, blog, or devotional
2. **Find viral moments** - Extract shareable video clips
3. **Create an audiogram** - Turn a powerful quote into a visual audio clip
4. **Translate** - Reach international audiences in 27 languages (Pro+)
5. **Ask the chatbot** - "What content should I create from this sermon?"

---

*Need help? Click the chat icon in the bottom right corner of your screen.*
