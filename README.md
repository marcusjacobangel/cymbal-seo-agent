# Cymbal SEO and blog skills agent

A Google ADK agent that reviews draft posts against an SEO checklist, uses a
file-based writing guide to develop posts, and drafts reusable `SKILL.md`
definitions. ADK loads the relevant skill and any reference it needs during
the conversation.

- `seo-checklist` reviews titles, descriptions, headings, links, images, and readability.
- `blog-writer` builds an outline and drafts a post using a local style guide.
- `skill-creator` uses format notes and an example to draft a skill definition.

The SEO rules are the heuristics used in the exercise. The bundled writing
guide is a replacement for the starter files supplied by the course.

## Run locally

Use Python 3.11 or later, the Google Cloud CLI, and your own Google Cloud
project with billing, the Vertex AI API, and access to Gemini 3.8 Flash.
From the repository root, run:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt

gcloud auth application-default login
export GOOGLE_GENAI_USE_ENTERPRISE=true
export GOOGLE_CLOUD_PROJECT=your-demo-project-id
export GOOGLE_CLOUD_LOCATION=global

adk run seo_skills_agent
```

Try asking the agent to draft a post about caring for outdoor gear and then
review it for the keyword “outdoor gear care.” The agent should load
`blog-writer` and its style guide for the draft, then `seo-checklist` for the
review. You can also ask for a skill definition for checking image alt text.

Course exercise and SDK reference are available in [Use Skills with ADK Agents](https://www.skills.google/focuses/168147?parent=catalog) and [ADK skills](https://adk.dev/skills/).
