# AGENTS.md - bayrak-oyunu Development History

## Project Overview
**bayrak-oyunu** (Flag Game) is an interactive web-based quiz game where users identify country flags within a time limit. Built with vanilla JavaScript, HTML5, and CSS3.

## Repository Information
- **Repository**: bayrak-oyunu
- **Language**: Turkish (TR)
- **Technology Stack**: HTML, CSS, JavaScript
- **Last Updated**: 2025-11-18

---

## Development Timeline

### Initial Release - April 20, 2025
**Commit**: `0884602` - "Add files via upload"  
**Author**: Furkankocman

#### Core Features Implemented
- **Game Mechanics**
  - 10 country flags quiz system
  - 5-second timer per question
  - Multiple choice interface (4 options per question)
  - Score tracking (correct/wrong answers)
  - Automatic elimination on timeout

- **Countries Included**
  - Türkiye, Almanya, Fransa, İtalya, İngiltere
  - Japonya, Brezilya, Amerika, Rusya, Çin
  - Flags sourced from `flagcdn.com` CDN

- **User Interface**
  - Turkish language interface with emoji indicators
  - Custom background image integration
  - Responsive design with semi-transparent container
  - Real-time feedback (✅ Doğru / ❌ Yanlış)
  - Timer countdown display (⏱️)

- **Game Flow**
  - Sequential question progression
  - 1-second delay between questions
  - 1.5-second timeout message on elimination
  - End game summary with results (🎉/😢/🤝)

#### Technical Implementation
- **`index.html`**: Semantic HTML5 structure with Turkish metadata
- **`script.js`**: 
  - Game state management
  - Timer implementation with `setInterval`
  - Random answer shuffling algorithm
  - Score tracking logic
- **`style.css`**: 
  - Flexbox-centered layout
  - Background image with overlay effect
  - Hover animations on buttons
  - Mobile-responsive design (90% width constraint)

#### File Structure
```
bayrak-oyunu/
├── README.md
└── bayrak/
    ├── index.html
    ├── script.js
    ├── style.css
    └── Ekran görüntüsü 2025-04-20 215239.png
```

---

## Key Design Decisions

1. **CDN Flag Images**: Used `flagcdn.com` for reliable, high-quality flag images (320px width)
2. **Fixed Timer**: 5-second countdown per question maintains consistent difficulty
3. **Elimination System**: Timeout results in wrong answer increment, keeping game progression
4. **Turkish Localization**: Full Turkish language support for target audience

---

## Future Enhancement Opportunities
- Difficulty levels (easy/medium/hard with varying timers)
- Expanded country database
- Leaderboard/high score system
- Sound effects and animations
- Multiple game modes (reverse mode: name → flag)
- Progress saving with localStorage

---

*This document is automatically maintained to track agent-assisted development and significant project changes.*
