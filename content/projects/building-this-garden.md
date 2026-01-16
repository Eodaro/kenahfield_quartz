---
title: Building This Digital Garden
tags:
  - project
  - quartz
  - web-development
date: 2024-01-16
---

# Building This Digital Garden

This digital garden is built with [Quartz](https://quartz.jzhao.xyz/), a fast, batteries-included static-site generator for publishing digital gardens and notes.

## Tech Stack

- **Quartz v4** - Static site generator
- **Markdown** - Content format
- **Git** - Version control
- **GitHub Pages** - Hosting (optional)

## Features

### Core Features
- 🔍 Full-text search
- 🗺️ Graph view of connections
- 🏷️ Tag-based organization
- 🌙 Dark/light mode
- 📱 Responsive design
- ⚡ Fast, static output

### Custom Styling

This garden uses a custom atmospheric ocean theme:

**Light Mode**: Misty sky → sea
- Soft blues and grays
- Gentle contrast

**Dark Mode**: Deep ocean
- Rich, deep tones
- Easy on the eyes

### Code Syntax Highlighting

Code blocks are beautifully rendered:

```javascript
// Example: Building connections
const connectIdeas = (note1, note2) => {
  return {
    source: note1,
    target: note2,
    strength: calculateRelevance(note1, note2)
  }
}
```

```python
# Python example
def grow_knowledge(notes):
    """Knowledge compounds over time"""
    for note in notes:
        note.connect_to_related()
        note.evolve()
    return interconnected_web
```

## Building and Publishing

### Local Development
```bash
# Build and serve locally
npm run docs

# Or use the Quartz CLI
npx quartz build --serve
```

### Publishing

Quartz can be deployed to:
- GitHub Pages
- Netlify
- Vercel
- Any static hosting service

## Future Enhancements

Ideas for expanding this garden:
- [ ] Add more content categories
- [ ] Integrate with Obsidian
- [ ] Add newsletter integration
- [ ] Create content templates
- [ ] Build custom plugins

---

Related: [[thoughts/digital-gardens|Digital Gardens]] | [[index|Home]]
