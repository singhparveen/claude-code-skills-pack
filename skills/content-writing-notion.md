# Content Writing Skill (Notion Integration)

> Write blog posts, articles, and long-form content with Claude Code, then publish drafts directly to a Notion database for editorial management. Supports full content lifecycle — outline, draft, revise, publish to Notion.

## When to Use

Use this skill when the user wants to:
- Write a blog post or article and save it to Notion
- Create a content draft with structured metadata (tags, status, category)
- Build an editorial calendar in Notion
- Move a draft through stages (Idea → Draft → Review → Published)
- Batch-create content outlines and push them to Notion

Trigger phrases: "write a blog post", "draft an article", "save to Notion", "content to Notion", "create a draft in Notion", "editorial calendar", "write and publish"

## Prerequisites

1. **Notion Integration** created at https://www.notion.so/my-integrations
   - Give it "Read content", "Insert content", and "Update content" permissions
2. **Notion Database** for your content pipeline with these properties (recommended):
   | Property | Type | Purpose |
   |---|---|---|
   | Title | Title | The content headline |
   | Status | Select | `Idea` / `Outline` / `Draft` / `Review` / `Published` |
   | Category | Select | `Blog` / `Tutorial` / `Opinion` / `Case Study` |
   | Tags | Multi-select | Topic tags for filtering |
   | Author | Person | Who wrote it |
   | Publish Date | Date | Target publish date |
   | Platform | Select | `Website` / `Medium` / `Dev.to` / `Hashnode` |
   | URL | URL | Published link (filled after publishing) |
3. **Share the database** with your Notion integration (click "..." → "Connections" → add your integration)
4. **Environment variables**:
   ```bash
   export NOTION_API_KEY="secret_your-notion-integration-token"
   export NOTION_CONTENT_DB_ID="your-database-id"
   ```
   Get the database ID from the Notion URL: `notion.so/{workspace}/{database_id}?v=...`

## Workflow

### Phase 1 — Content Brief

1. Ask the user for:
   - **Topic**: What are we writing about?
   - **Audience**: Who is reading this? (beginners, practitioners, decision-makers)
   - **Format**: Blog post, tutorial, listicle, opinion piece, case study?
   - **Target length**: Short (500-800 words), Medium (1,000-1,500), Long (2,000+)
   - **Key points**: Anything specific that must be covered?
2. If the user provides just a topic, infer reasonable defaults and confirm.

### Phase 2 — Outline

Generate a structured outline before writing:

```markdown
# [Title]

## Hook / Introduction
- Opening angle: [what draws the reader in]
- Context: [why this matters now]

## Section 1: [Heading]
- Key point A
- Key point B
- Example or analogy

## Section 2: [Heading]
- Key point A
- Key point B
- Code snippet / diagram / screenshot opportunity

## Section 3: [Heading]
- Key point A
- Key point B

## Conclusion / Takeaway
- Summary of key lessons
- Call to action (try it, comment, share)

## Metadata
- Category: [Blog / Tutorial / Opinion / Case Study]
- Tags: [tag1, tag2, tag3]
- Target length: [X words]
```

Present the outline for approval. Revise if needed.

### Phase 3 — Write the Draft

Write the full content following these principles:

- **Lead with value**: No throat-clearing. First paragraph should hook or teach.
- **Use subheadings**: Every 200-300 words. Scannable structure.
- **Short paragraphs**: 2-4 sentences max. One idea per paragraph.
- **Code blocks**: Syntax-highlighted, with comments explaining non-obvious lines.
- **Concrete examples**: Replace abstract advice with specific scenarios.
- **Active voice**: "Deploy the container" not "The container should be deployed."
- **No filler**: Cut "In this article, we will discuss..." and "As we all know..."

Save the draft locally as a markdown file:
```bash
# Save to a local drafts directory
mkdir -p ./drafts
# Filename: slugified title with date
```

### Phase 4 — Push to Notion

Create a new page in the Notion content database:

```bash
curl -s -X POST "https://api.notion.com/v1/pages" \
  -H "Authorization: Bearer $NOTION_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Notion-Version: 2022-06-28" \
  -d '{
    "parent": { "database_id": "'"$NOTION_CONTENT_DB_ID"'" },
    "properties": {
      "Title": {
        "title": [{ "text": { "content": "YOUR TITLE HERE" } }]
      },
      "Status": {
        "select": { "name": "Draft" }
      },
      "Category": {
        "select": { "name": "Blog" }
      },
      "Tags": {
        "multi_select": [
          { "name": "tag1" },
          { "name": "tag2" }
        ]
      },
      "Platform": {
        "select": { "name": "Website" }
      }
    },
    "children": [
      {
        "object": "block",
        "type": "heading_2",
        "heading_2": {
          "rich_text": [{ "type": "text", "text": { "content": "Section Heading" } }]
        }
      },
      {
        "object": "block",
        "type": "paragraph",
        "paragraph": {
          "rich_text": [{ "type": "text", "text": { "content": "Paragraph content here..." } }]
        }
      },
      {
        "object": "block",
        "type": "code",
        "code": {
          "rich_text": [{ "type": "text", "text": { "content": "code block content" } }],
          "language": "bash"
        }
      }
    ]
  }'
```

The content body must be converted from markdown to Notion block format:
- `## Heading` → `heading_2` block
- `### Heading` → `heading_3` block
- Paragraphs → `paragraph` blocks
- `` ```code``` `` → `code` blocks with language
- `- item` → `bulleted_list_item` blocks
- `1. item` → `numbered_list_item` blocks
- `> quote` → `quote` blocks
- `---` → `divider` blocks

**Important**: Notion API has a limit of 100 blocks per request. For long content, batch the blocks into multiple `PATCH` requests to append children:

```bash
curl -s -X PATCH "https://api.notion.com/v1/blocks/{page_id}/children" \
  -H "Authorization: Bearer $NOTION_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Notion-Version: 2022-06-28" \
  -d '{ "children": [ ...next batch of blocks... ] }'
```

### Phase 5 — Confirm & Summarize

Report back to the user:
- Notion page URL (from the API response `url` field)
- Status set to "Draft"
- Word count and estimated read time
- Next step: review in Notion, then move status to "Review" → "Published"

## Updating Existing Content

To update a page's properties (e.g., move from Draft → Review):

```bash
curl -s -X PATCH "https://api.notion.com/v1/pages/{page_id}" \
  -H "Authorization: Bearer $NOTION_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Notion-Version: 2022-06-28" \
  -d '{
    "properties": {
      "Status": { "select": { "name": "Review" } }
    }
  }'
```

## Editorial Calendar View

Query the database to show upcoming content:

```bash
curl -s -X POST "https://api.notion.com/v1/databases/$NOTION_CONTENT_DB_ID/query" \
  -H "Authorization: Bearer $NOTION_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Notion-Version: 2022-06-28" \
  -d '{
    "filter": {
      "property": "Status",
      "select": { "does_not_equal": "Published" }
    },
    "sorts": [{ "property": "Publish Date", "direction": "ascending" }]
  }'
```

## Customization Points

| Variable | Description | Where to Set |
|---|---|---|
| `NOTION_API_KEY` | Notion integration secret token | `.env` or shell export |
| `NOTION_CONTENT_DB_ID` | Database ID for content pipeline | `.env` or shell export |
| Database properties | Add/remove columns to match your workflow | Notion UI |
| Writing style | Adjust Phase 3 principles to your voice | Edit skill file |
| Block conversion | Extend markdown-to-Notion mapping for custom blocks | Phase 4 logic |

## Troubleshooting

| Issue | Fix |
|---|---|
| 401 Unauthorized | Check `NOTION_API_KEY` is correct and not expired |
| 404 Database not found | Ensure the database is shared with your integration |
| 400 Validation error | A property name doesn't match. Check exact casing in Notion. |
| Blocks not appearing | Check the 100-block limit. Use PATCH to append in batches. |
| Rich text truncated | Notion rich text has a 2,000 character limit per block. Split long paragraphs. |
| Code blocks missing language | Set the `language` field — Notion requires it for code blocks. |
