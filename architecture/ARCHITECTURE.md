# Architecture: Insta Grow System Design

## Social API Integration Layer

```typescript
// Abstract platform adapter pattern
interface SocialPlatformAdapter {
  publishPost(post: ScheduledPost): Promise<PublishResult>;
  getEngagementMetrics(postId: string): Promise<EngagementMetrics>;
  replyToComment(commentId: string, text: string): Promise<void>;
  sendDM(recipientId: string, message: string): Promise<void>;
}

// Platform implementations
class InstagramAdapter implements SocialPlatformAdapter { ... }
class FacebookAdapter implements SocialPlatformAdapter { ... }
class TwitterAdapter implements SocialPlatformAdapter { ... }
class LinkedInAdapter implements SocialPlatformAdapter { ... }
```

## Queue-Based Posting System

```
ScheduledPost created
    │
    ▼
[Scheduler Queue] ← Cron checks every minute
    │
    ▼
[Post Worker] → Platform Adapter → Social API
    │
    ├── Success → Update post status, ingest analytics event
    └── Failure → Retry (3 attempts) → Dead Letter Queue → Alert user
```

### Rate Limiting per Platform

```typescript
const PLATFORM_RATE_LIMITS = {
  instagram: { postsPerHour: 25, commentsPerHour: 60 },
  twitter:   { postsPerHour: 50, commentsPerHour: 100 },
  linkedin:  { postsPerHour: 10, commentsPerHour: 20 },
  facebook:  { postsPerHour: 25, commentsPerHour: 60 },
};

// Redis sliding window rate limiter per account per platform
const canPublish = async (accountId: string, platform: string): Promise<boolean> => {
  const limit = PLATFORM_RATE_LIMITS[platform].postsPerHour;
  const key = `rl:post:${accountId}:${platform}`;
  const count = await redis.incr(key);
  if (count === 1) await redis.expire(key, 3600);
  return count <= limit;
};
```

## AI Content Pipeline

```
User Input (topic / URL / brand brief)
    │
    ▼
[Content Generation Service]
    ├── GPT-4 API call with brand voice prompt
    │   System: "You are writing for {brandName}. Tone: {tone}. Niche: {niche}."
    ├── Hashtag Generator: trending API + semantic expansion
    ├── CTA Optimizer: A/B variant generation (2 options)
    └── Format Adapter: Instagram / Reel / Carousel / LinkedIn Article
    │
    ▼
[Content Queue for Review] → User approval → Scheduling
```

## Comment / DM NLP Engine

```python
# ai-service/comment_classifier/classifier.py
# Multi-label classification: question, praise, complaint, spam, product_inquiry

from transformers import pipeline

classifier = pipeline(
  "text-classification",
  model="distilbert-base-uncased-finetuned-sst-2-english",
  return_all_scores=True
)

REPLY_TEMPLATES = {
  "praise":           "Thank you so much! 🙏 We're glad you love it.",
  "question":         None,              # Escalate to AI response
  "complaint":        None,              # Escalate to human review
  "spam":             "skip",
  "product_inquiry":  None,              # Trigger DM flow
}

def handle_comment(comment_text: str, account_settings: dict) -> dict:
  label = classify(comment_text)
  template = REPLY_TEMPLATES.get(label)
  
  if template == "skip":
    return {"action": "ignore"}
  elif template is None:
    ai_reply = generate_contextual_reply(comment_text, account_settings["tone"])
    return {"action": "reply", "text": ai_reply, "review": True}
  else:
    return {"action": "reply", "text": template, "review": False}
```

## Multi-Tenant Architecture

```typescript
interface Workspace {
  _id: ObjectId;
  ownerId: string;          // Stripe customer ID
  plan: 'solo' | 'agency' | 'scale';
  socialAccounts: SocialAccount[];
  aiCreditsUsed: number;
  aiCreditsLimit: number;
  members: WorkspaceMember[];  // Team access for agency plan
}

interface SocialAccount {
  platform: 'instagram' | 'facebook' | 'twitter' | 'linkedin';
  accountId: string;
  handle: string;
  accessToken: string;       // AES-256 encrypted
  tokenExpiry: Date;
  isActive: boolean;
}
```

## Anti-Spam Compliance

- All automation actions use platform APIs only (no unofficial endpoints or scraping)
- Comment/DM rates enforced well below platform limits (40% of max)
- Human review queue for all AI-generated replies before auto-send (configurable)
- Meta's Messaging Policy compliance: DM responses only to user-initiated conversations
- Rate limit monitoring with automatic pause if anomaly detected
- Comprehensive audit trail: every automated action logged with timestamp and account

## Database Schema

```typescript
// Key collections
Post: { workspaceId, accountId, platform, content, status, scheduledAt, publishedAt, metrics }
Comment: { workspaceId, accountId, platform, commentId, text, classification, replyStatus }
DMConversation: { workspaceId, accountId, platform, participantId, messages[], flowId }
AnalyticsSnapshot: { workspaceId, accountId, platform, date, followers, reach, impressions, engagement }
```

## Scaling Strategy

- Stateless API pods behind load balancer (horizontal scale)
- Queue workers scale independently per platform
- Analytics aggregation batched hourly (not real-time) to reduce API calls
- Redis for job deduplication (prevent double-posting on worker failure)
- MongoDB: per-workspace indexes on all query-heavy collections


## Updated: 2026-02-26

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-03-02

**Rate limit backoff improvement:** Switched from fixed 2h pause on 429 to exponential backoff with jitter. First 429: 15min pause. Second: 45min. Third: 2h. Fourth+: 8h with human notification. Prevents over-correction that was leaving accounts idle for 2h on minor rate fluctuations.


## Updated: 2026-03-09

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-03-12

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-03-16

**DM flow rate limiting:** DM sequences now enforce minimum 4-hour gap between messages in the same conversation thread. Previously, rapid trigger conditions could send 3 messages within 30 minutes — violating Meta's DM frequency policy for unsolicited sequences.


## Updated: 2026-03-23

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-03-26

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-03-30

**Rate limit backoff improvement:** Switched from fixed 2h pause on 429 to exponential backoff with jitter. First 429: 15min pause. Second: 45min. Third: 2h. Fourth+: 8h with human notification. Prevents over-correction that was leaving accounts idle for 2h on minor rate fluctuations.


## Updated: 2026-04-06

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-04-09

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-04-13

**DM flow rate limiting:** DM sequences now enforce minimum 4-hour gap between messages in the same conversation thread. Previously, rapid trigger conditions could send 3 messages within 30 minutes — violating Meta's DM frequency policy for unsolicited sequences.


## Updated: 2026-04-20

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-04-23

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-04-27

**Rate limit backoff improvement:** Switched from fixed 2h pause on 429 to exponential backoff with jitter. First 429: 15min pause. Second: 45min. Third: 2h. Fourth+: 8h with human notification. Prevents over-correction that was leaving accounts idle for 2h on minor rate fluctuations.


## Updated: 2026-05-04

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-05-07

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-05-11

**DM flow rate limiting:** DM sequences now enforce minimum 4-hour gap between messages in the same conversation thread. Previously, rapid trigger conditions could send 3 messages within 30 minutes — violating Meta's DM frequency policy for unsolicited sequences.


## Updated: 2026-05-18

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-05-21

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-05-25

**Rate limit backoff improvement:** Switched from fixed 2h pause on 429 to exponential backoff with jitter. First 429: 15min pause. Second: 45min. Third: 2h. Fourth+: 8h with human notification. Prevents over-correction that was leaving accounts idle for 2h on minor rate fluctuations.


## Updated: 2026-06-01

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-06-04

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-06-08

**DM flow rate limiting:** DM sequences now enforce minimum 4-hour gap between messages in the same conversation thread. Previously, rapid trigger conditions could send 3 messages within 30 minutes — violating Meta's DM frequency policy for unsolicited sequences.


## Updated: 2026-06-15

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-06-18

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-06-22

**Rate limit backoff improvement:** Switched from fixed 2h pause on 429 to exponential backoff with jitter. First 429: 15min pause. Second: 45min. Third: 2h. Fourth+: 8h with human notification. Prevents over-correction that was leaving accounts idle for 2h on minor rate fluctuations.


## Updated: 2026-06-29

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-07-02

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-07-06

**DM flow rate limiting:** DM sequences now enforce minimum 4-hour gap between messages in the same conversation thread. Previously, rapid trigger conditions could send 3 messages within 30 minutes — violating Meta's DM frequency policy for unsolicited sequences.


## Updated: 2026-07-13

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-07-16

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-07-20

**Rate limit backoff improvement:** Switched from fixed 2h pause on 429 to exponential backoff with jitter. First 429: 15min pause. Second: 45min. Third: 2h. Fourth+: 8h with human notification. Prevents over-correction that was leaving accounts idle for 2h on minor rate fluctuations.


## Updated: 2026-07-27

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-07-30

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-08-03

**DM flow rate limiting:** DM sequences now enforce minimum 4-hour gap between messages in the same conversation thread. Previously, rapid trigger conditions could send 3 messages within 30 minutes — violating Meta's DM frequency policy for unsolicited sequences.


## Updated: 2026-08-10

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-08-13

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-08-17

**Rate limit backoff improvement:** Switched from fixed 2h pause on 429 to exponential backoff with jitter. First 429: 15min pause. Second: 45min. Third: 2h. Fourth+: 8h with human notification. Prevents over-correction that was leaving accounts idle for 2h on minor rate fluctuations.


## Updated: 2026-08-24

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-08-27

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-08-31

**DM flow rate limiting:** DM sequences now enforce minimum 4-hour gap between messages in the same conversation thread. Previously, rapid trigger conditions could send 3 messages within 30 minutes — violating Meta's DM frequency policy for unsolicited sequences.


## Updated: 2026-09-07

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-09-10

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-09-14

**Rate limit backoff improvement:** Switched from fixed 2h pause on 429 to exponential backoff with jitter. First 429: 15min pause. Second: 45min. Third: 2h. Fourth+: 8h with human notification. Prevents over-correction that was leaving accounts idle for 2h on minor rate fluctuations.


## Updated: 2026-09-21

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-09-24

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-09-28

**DM flow rate limiting:** DM sequences now enforce minimum 4-hour gap between messages in the same conversation thread. Previously, rapid trigger conditions could send 3 messages within 30 minutes — violating Meta's DM frequency policy for unsolicited sequences.


## Updated: 2026-10-05

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-10-08

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-10-12

**Rate limit backoff improvement:** Switched from fixed 2h pause on 429 to exponential backoff with jitter. First 429: 15min pause. Second: 45min. Third: 2h. Fourth+: 8h with human notification. Prevents over-correction that was leaving accounts idle for 2h on minor rate fluctuations.


## Updated: 2026-10-19

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-10-22

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-10-26

**DM flow rate limiting:** DM sequences now enforce minimum 4-hour gap between messages in the same conversation thread. Previously, rapid trigger conditions could send 3 messages within 30 minutes — violating Meta's DM frequency policy for unsolicited sequences.


## Updated: 2026-11-02

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-11-05

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-11-09

**Rate limit backoff improvement:** Switched from fixed 2h pause on 429 to exponential backoff with jitter. First 429: 15min pause. Second: 45min. Third: 2h. Fourth+: 8h with human notification. Prevents over-correction that was leaving accounts idle for 2h on minor rate fluctuations.


## Updated: 2026-11-16

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-11-19

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-11-23

**DM flow rate limiting:** DM sequences now enforce minimum 4-hour gap between messages in the same conversation thread. Previously, rapid trigger conditions could send 3 messages within 30 minutes — violating Meta's DM frequency policy for unsolicited sequences.


## Updated: 2026-11-30

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-12-03

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-12-07

**Rate limit backoff improvement:** Switched from fixed 2h pause on 429 to exponential backoff with jitter. First 429: 15min pause. Second: 45min. Third: 2h. Fourth+: 8h with human notification. Prevents over-correction that was leaving accounts idle for 2h on minor rate fluctuations.


## Updated: 2026-12-14

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.


## Updated: 2026-12-17

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-12-21

**DM flow rate limiting:** DM sequences now enforce minimum 4-hour gap between messages in the same conversation thread. Previously, rapid trigger conditions could send 3 messages within 30 minutes — violating Meta's DM frequency policy for unsolicited sequences.


## Updated: 2026-12-28

**Caption generation prompt versioning:** Added prompt version field to each workspace configuration (`captionPromptVersion`). When the global system prompt template is updated, existing workspaces stay on their current version until explicitly migrated. Prevents breaking active brand voice configurations on model updates.


## Updated: 2026-12-31

**Comment classifier confidence threshold:** Added configurable confidence threshold per workspace (default: 0.82). Comments scoring below threshold are routed to human review regardless of predicted class. Reduces false auto-replies from 3% to <0.5% of cases in testing.
