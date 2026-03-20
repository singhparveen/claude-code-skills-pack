# LinkedIn Posting Skill (Buffer Integration)

> Draft LinkedIn posts in your authentic voice, then schedule them directly to Buffer for publishing. Supports single posts, carousels, and multi-day content queues.

## When to Use

Use this skill when the user wants to:
- Draft a LinkedIn post and schedule it via Buffer
- Create a batch of LinkedIn posts for the week
- Build a carousel and push it to Buffer
- Review and refine a LinkedIn draft before scheduling
- Check their Buffer queue status

Trigger phrases: "LinkedIn post", "schedule on LinkedIn", "post to Buffer", "write a LinkedIn post about", "queue this for LinkedIn", "LinkedIn carousel", "Buffer queue"

## Prerequisites

1. **Buffer account** with a connected LinkedIn profile
2. **Buffer Access Token** set as an environment variable:
   ```bash
   export BUFFER_ACCESS_TOKEN="your-buffer-access-token"
   ```
   Get your token from: https://buffer.com/developers/api → Create an App → Access Token
3. Know your **Buffer Profile ID** for LinkedIn (the skill will fetch it if not provided):
   ```bash
   export BUFFER_LINKEDIN_PROFILE_ID="your-profile-id"
   ```

## Workflow

### Phase 1 — Discover Profile ID (first-time setup)

If the user hasn't set `BUFFER_LINKEDIN_PROFILE_ID`, fetch it:

```bash
curl -s "https://api.bufferapp.com/1/profiles.json?access_token=$BUFFER_ACCESS_TOKEN" | jq '.[] | select(.service == "linkedin") | {id, service_username}'
```

Save the `id` value as `BUFFER_LINKEDIN_PROFILE_ID`.

### Phase 2 — Draft the Post

1. Ask the user for the **topic** or accept the content they've provided.
2. Draft the post following these LinkedIn best practices:
   - **Hook** (first 2 lines): Pattern-interrupt or bold claim — this shows above "see more"
   - **Body**: Short paragraphs (1-3 lines each). Use line breaks liberally. No walls of text.
   - **Value**: Teach something, share a lesson, or provoke thought
   - **CTA**: End with a question or soft ask to drive engagement
   - **Hashtags**: 3-5 relevant hashtags at the bottom
   - **Length**: 800-1,300 characters performs best (not too short, not a novel)
3. Present the draft to the user for review.

#### Post Format Templates

**Lesson Learned:**
```
I made a mass mistake with [topic].

Here's what happened:
[2-3 sentences of context]

What I learned:
→ Lesson 1
→ Lesson 2
→ Lesson 3

[Reflection or takeaway]

What's your experience with [topic]?

#hashtag1 #hashtag2 #hashtag3
```

**How-To / Tutorial:**
```
[Bold claim about what's possible]

Here's exactly how to do it (step by step):

Step 1: [Action]
Step 2: [Action]
Step 3: [Action]
Step 4: [Action]
Step 5: [Action]

The result? [Outcome]

Save this for later. ♻️ Repost if it helped someone.

#hashtag1 #hashtag2 #hashtag3
```

**Hot Take / Opinion:**
```
Unpopular opinion: [statement]

Here's why:

[Argument in 3-5 short paragraphs]

Agree or disagree? Tell me in the comments 👇

#hashtag1 #hashtag2 #hashtag3
```

**Carousel (text-based, for image generation):**
```
Slide 1 (Cover): [Title — bold, curiosity-driven]
Slide 2: [Problem or context]
Slide 3-7: [One key point per slide]
Slide 8: [Summary or recap]
Slide 9 (CTA): [Follow for more / Save this / Comment your take]
```

### Phase 3 — Schedule via Buffer

Once the user approves the draft, schedule it:

**Immediate post (add to Buffer queue):**
```bash
curl -s -X POST "https://api.bufferapp.com/1/updates/create.json" \
  -d "access_token=$BUFFER_ACCESS_TOKEN" \
  -d "profile_ids[]=$BUFFER_LINKEDIN_PROFILE_ID" \
  --data-urlencode "text=YOUR POST CONTENT HERE" \
  -d "now=false"
```

**Scheduled post (specific time):**
```bash
curl -s -X POST "https://api.bufferapp.com/1/updates/create.json" \
  -d "access_token=$BUFFER_ACCESS_TOKEN" \
  -d "profile_ids[]=$BUFFER_LINKEDIN_PROFILE_ID" \
  --data-urlencode "text=YOUR POST CONTENT HERE" \
  -d "scheduled_at=2025-01-15T14:00:00Z"
```

**Post immediately (skip queue):**
```bash
curl -s -X POST "https://api.bufferapp.com/1/updates/create.json" \
  -d "access_token=$BUFFER_ACCESS_TOKEN" \
  -d "profile_ids[]=$BUFFER_LINKEDIN_PROFILE_ID" \
  --data-urlencode "text=YOUR POST CONTENT HERE" \
  -d "now=true"
```

### Phase 4 — Confirm & Queue Check

After scheduling, verify by checking the pending queue:

```bash
curl -s "https://api.bufferapp.com/1/profiles/$BUFFER_LINKEDIN_PROFILE_ID/updates/pending.json?access_token=$BUFFER_ACCESS_TOKEN" | jq '.[0:5] | .[] | {text: .text[0:80], scheduled_at: .scheduled_at}'
```

Report back to the user:
- Confirmation that the post was queued
- Scheduled date/time
- Position in the queue

## Batch Posting (Weekly Queue)

For batch content creation, loop through multiple posts:

1. Ask the user for 3-7 topics for the week
2. Draft all posts in sequence, presenting each for approval
3. Schedule them with staggered times (e.g., Mon/Wed/Fri at 9 AM)
4. Show a summary table of all scheduled posts:

```
| Day       | Time     | Topic                          | Status    |
|-----------|----------|--------------------------------|-----------|
| Monday    | 9:00 AM  | 5 lessons from deploying K8s   | Scheduled |
| Wednesday | 9:00 AM  | Why IaC matters in 2025        | Scheduled |
| Friday    | 9:00 AM  | My cert study framework        | Scheduled |
```

## Customization Points

| Variable | Description | Where to Set |
|---|---|---|
| `BUFFER_ACCESS_TOKEN` | Buffer API access token | `.env` or shell export |
| `BUFFER_LINKEDIN_PROFILE_ID` | Your LinkedIn profile ID in Buffer | `.env` or shell export |
| Voice/tone | Adjust the post templates to match your brand voice | Edit templates above |
| Posting schedule | Default queue times in Buffer settings | Buffer UI → Posting Schedule |
| Hashtag strategy | Maintain a list of your go-to hashtags per topic | Create a `hashtags.json` file |

## Troubleshooting

| Issue | Fix |
|---|---|
| 401 Unauthorized | Buffer token expired. Generate a new one at buffer.com/developers |
| Profile not found | Run the profile discovery command in Phase 1 |
| Post not appearing in queue | Check Buffer UI — it may be in "Drafts" if approval is required |
| Character limit exceeded | LinkedIn limit is ~3,000 chars. Trim or split into a carousel |
| Emojis not rendering | Use Unicode emojis, not shortcodes. Buffer passes them through. |
| Scheduled time in the past | Buffer will reject it. Use a future ISO 8601 timestamp. |
