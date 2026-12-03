# Podcast proposals: rhit-nayeems

Two podcasts our team could use for Lab 1. Counts and transcript formats were checked against each show's RSS feed on Dec 3, 2026.

## 1. Talk Python To Me

- **Link:** https://talkpython.fm (RSS: https://talkpython.fm/episodes/rss)
- **What it is:** Weekly interviews (about an hour each) with Python developers about AI/ML, data science, web frameworks and tooling.
- **Why it's interesting to search:** Lots of specific, technical content spread across hundreds of hours. Good questions for RAG: "Which episodes talk about vector databases?", "What have guests said about `uv`?", "How do people deploy LLM apps in Python?" The topic also lines up with what we're building in this course.
- **Transcripts:** Caption files (`.vtt`) with speaker labels. Every episode in the feed has a `<podcast:transcript type="text/vtt">` link, e.g. https://talkpython.fm/episodes/show/570/free-threaded-python.vtt. No Whisper needed.
- **Episodes:** About 570 (569 in the feed, back to March 2015).

## 2. Darknet Diaries

- **Link:** https://darknetdiaries.com (RSS: https://feeds.megaphone.fm/darknetdiaries)
- **What it is:** Jack Rhysider's true stories about hacking, cybercrime, and security, many with interviews of the people involved.
- **Why it's interesting to search:** Story-driven episodes full of named people, groups, malware, and techniques. Good for questions like "Which episodes involve social engineering?" or "What happened with the NotPetya attack?" A different subject from Talk Python, so our search covers more than one domain.
- **Transcripts:** Caption files (`.vtt`, generated with Descript). 177 of the 184 feed items link a `.vtt` file and 1 links plain text; the few without could be transcribed with Whisper.
- **Episodes:** About 180 (184 items in the feed, back to September 2017).

## Notes for the team

- Both shows publish `.vtt` captions, so they cost nothing to add. Lab 1 also needs some **audio-only** shows for Whisper; Hard Fork (about 228 episodes, audio only) is one option, roughly 13 hours of Whisper time at about 17× realtime.
