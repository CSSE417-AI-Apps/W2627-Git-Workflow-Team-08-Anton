# craftma801 Podcast Picks

## 1. Critical Role (VTT available)

- **Link:** [Critical Role on YouTube](https://www.youtube.com/@criticalrole) · [critrole.com](https://critrole.com/)
- **Why the transcripts would be interesting to search:** It follows one long story which makes it good for questions that need information from many episodes. It has lots of named characters, places and spells. That tests whether search handles made-up names that a general model wouldn't know. 
- **Where the transcripts come from:** YouTube closed captions on the official Critical Role channel. Each episode is sent to a professional transcription team, and Critical Role's own caption editors then edit the captions ([CR Transcript & Closed Captions Update](https://critrole.com/cr-transcript-closed-captions-update/)). Campaign 1 and the early Campaign 2 captions were made by the fan group CR Transcript.
- **Transcript type:** WebVTT (`.vtt`), downloaded with `yt-dlp --write-subs --sub-langs en --sub-format vtt --skip-download <url>`. No Whisper needed. Caveat: an episode only has YouTube's auto-generated captions for about the first week after it airs, until the edited captions replace them.
- **Number of episodes:** 421 main campaign episodes (Campaign 1: 115, Campaign 2: 141, Campaign 3: 121, Campaign 4: 44 and still running), plus 77 one-shots and some miniseries ([Wikipedia, Dec 2026](https://en.wikipedia.org/wiki/List_of_Critical_Role_episodes)). Most episodes are 3–4+ hours long.

## 2. Conan O'Brien Needs a Friend (audio only, needs Whisper)

- **Link:** [Apple Podcasts](https://podcasts.apple.com/us/podcast/conan-obrien-needs-a-friend/id1438054347) · [RSS feed](https://feeds.simplecast.com/dHoohVNH)
- **Why the transcripts would be interesting to search:** Each episode has a different celebrity guest, so you can test questions about a specific guest.
- **Where the transcripts come from:** No transcripts are published. The public RSS feed (hosted on Simplecast) has no `podcast:transcript` tags, only MP3 audio. Transcripts would have to be generated from the downloaded audio using Whisper.
- **Transcript type:** Audio (`audio/mpeg` MP3). Transcribe with Whisper and output to `.vtt` or `.srt` to keep the timestamps.
- **Number of episodes:** 755 items in the RSS feed as of Dec 3, 2026 (2018–present, weekly). About 432 are full-length episodes (45+ min); the rest are shorter bonus or segment episodes. That's roughly 577 hours of audio in total.
