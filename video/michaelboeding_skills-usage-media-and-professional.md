# michaelboeding/skills — usage: base media, professional, and producer agents

Detail for `michaelboeding_skills/README.md`. Open for example trigger prompts and the detailed cmo-agent flow. What each skill does and which API keys it needs are in the README catalog tables.

## Base skill trigger examples

- **image-generation**: "generate an image of a sunset over mountains", "create a cyberpunk cityscape at night", "make a watercolor painting of a cat".
- **icon-generation**: "generate an icon for a music app", "create a flat style settings gear icon", "make a 3D shopping cart icon for my e-commerce app".
- **background-remove**: "remove the background from this photo", "make this image transparent", "cut out the product from this image".
- **video-generation**: "generate a video of waves crashing on a beach at sunset", "create a cinematic drone shot flying over mountains", "make a video of a cat playing with yarn".
- **voice-generation**: "read this text aloud: 'Hello, welcome to my podcast'", "generate a voiceover for this script", "create narration for my video using a deep male voice".
- **music-generation**: "create an upbeat pop song about summer", "generate a cinematic orchestral soundtrack", "make a lo-fi hip hop beat for studying".
- **slide-generation**: "create slides from this content: [paste JSON]", "generate a PowerPoint presentation for my pitch", "make slides for my market research report".
- **device-framer**: "frame this screenshot in an iPhone 16 Pro", "wrap this screen recording in a device mockup", "put this in an iPhone 17 Pro in cosmic orange on a dark background".
- **chart-generation**: "create a bar chart comparing our features to competitors", "plot our monthly revenue: [100, 150, 220, 350]", "generate a competitive positioning matrix", "create a TAM/SAM/SOM chart: TAM $50B, SAM $5B, SOM $500M", "make a pie chart showing use of funds".

## cmo-agent in detail

AI Chief Marketing Officer: enter a URL and get a full marketing team deployed. Triggers: "be my AI CMO for https://mysite.com", "run a full SEO audit on https://myapp.io and give me exact fixes", "find Reddit and Hacker News opportunities for my product", "write SEO articles for my site and create a content calendar".

How it works: (1) onboarding — just provide a URL plus optional context; (2) site audit — `site_audit.py` crawls the site and scores SEO/Accessibility/Performance/Best Practices; (3) 6 agents deploy in parallel (SEO, GEO, Content Writer, Reddit, HN, X/Twitter); (4) cross-channel synthesis with narrative spines and content cascades; (5) a terminal-formatted dashboard with scores, opportunities, and prioritized actions.

Output includes an SEO audit with exact copy-paste-ready HTML fix snippets, GEO recommendations with JSON-LD schema code, full 1500–3000 word SEO articles ready to publish, Reddit comments for specific active threads with risk levels, a Show HN submission with founder comment and objection responses, tweet threads with a 7-day content calendar and influencer targets, and a prioritized "Do This Now" action list. Its optional PageSpeed/Lighthouse keys are in the setup detail file.

## Professional agent trigger examples

- **brand-research-agent**: "analyze the Nike brand from their website", "research Apple's brand guidelines", "what's the brand voice for Stripe?"
- **product-engineer-agent**: "design a new portable phone charger", "I have an idea for a smart water bottle, help me develop it", "create a product spec for a pet feeding device", "design a modular desk organizer and show me concept renders", "create an exploded view of my product design".
- **market-researcher-agent**: "what's the market size for smart home devices?", "research the plant-based food market trends", "is there an opportunity in sustainable packaging?"
- **patent-lawyer-agent** (IP guidance and patent drafting, informational only): "is my invention patentable?", "search for prior art on foldable drone designs", "should I patent this or keep it as trade secret?", "draft a full patent application for my invention", "create a patent with figures for my self-watering planter".
- **patent-prosecution-agent** (companion to patent-lawyer-agent): "I received an office action rejecting my claims under 103, help me respond", "analyze this office action and tell me what the examiner is saying", "amend my claims to overcome this 102 rejection", "write arguments distinguishing my invention over the cited prior art", "I got a final rejection, should I file an RCE or appeal?", "prepare an appeal brief for the PTAB".
- **pitch-deck-agent**: "create a pitch deck for my AI startup", "build a seed round presentation", "make investor slides for my SaaS company".
- **copywriter-agent**: "write headlines for our product launch", "create ad copy for our Black Friday sale", "write landing page copy for our new app".
- **competitive-intel-agent**: "analyze our competitors: Salesforce, HubSpot, Pipedrive", "what are Notion's weaknesses?", "create a competitive battlecard for sales".
- **review-analyst-agent**: "analyze reviews for our product on Amazon", "what are people complaining about with [competitor]?", "find the top issues we should fix from customer feedback".

## Producer agent trigger examples

- **video-producer-agent**: "create a 30-second product video for my headphones", "make a demo video for my SaaS app", "create an explainer video about how our service works".
- **podcast-producer-agent**: "create a 5-minute podcast about AI with two hosts", "make a fake interview between Einstein and Elon Musk", "create an educational podcast episode about climate change".
- **audio-producer-agent**: "create a 30-second radio ad for our coffee brand", "generate an audiobook narration for this chapter", "make a meditation audio with calming background music".
- **social-producer-agent**: "create a launch kit: 1 reel, 5 carousel images", "make a week of social content for our product", "create TikTok content for our new feature".
- **app-demo-agent**: "here's a screen recording of my app — turn it into a polished demo video", "add voiceover to this screen recording: ~/Desktop/demo.mp4", "take ~/Desktop/recording.mov, frame it in iPhone 17 Pro, add narration and music".
