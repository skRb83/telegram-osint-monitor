## OSINT Monitoring of Telegram Channels
### Make.com + Gemini API + Telegram Bot API

### Problem
Manually tracking 10 specialized Telegram channels 
took 1–2 hours per day. Needed a system for continuous 
monitoring that delivers only relevant content.

### Solution
Automated OSINT aggregator with AI summarization.
Sources selected for a specific analytical task.
System runs 24/7 with no manual effort.

### How It Works
~10 Telegram channel RSS feeds (trigger every 15 min)
→ Tools: data normalization and variables
→ Gemini API: filtering by key parameters
  + structured summary generation
→ Telegram Bot: delivery to personal messages
  (format: publication date · source · summary · link)

### Results
- 24/7 monitoring of 10 channels with zero manual work
- Saves 1–2 hours/day previously spent on manual review
- Structured digest instead of raw post feed

### Stack
Make.com · RSS · Google Gemini API · Telegram Bot API

### Workflow

![Workflow](https://github.com/heysattelite/make.com-telegram-osint-monitor/blob/main/screenshots/workflow.jpg)

### Bot Output

![Bot preview](https://github.com/heysattelite/make.com-telegram-osint-monitor/blob/main/screenshots/bot-preview.jpg)

![Full message](https://github.com/heysattelite/make.com-telegram-osint-monitor/blob/main/screenshots/bot-message.jpg)
