# 🎮 MobileTris

Mobile-optimized Tetris web game with neon arcade aesthetic.

## Features

- **Touch Controls**: Button-based + swipe gestures on game canvas
- **Neon Arcade Aesthetic**: Glowing pieces, scanline effect, dark theme
- **Sound Effects**: Web Audio API synthesized sounds
- **Haptic Feedback**: Vibration on piece lock and line clears
- **Ghost Piece**: See where your piece will land
- **DAS (Delayed Auto Shift)**: Hold buttons for auto-repeat
- **Lock Delay**: Brief window to slide pieces before locking
- **7-Bag Randomizer**: Fair piece distribution
- **Responsive**: Adapts to any screen size
- **Keyboard Support**: Arrow keys + Space for desktop play

## Controls

### Touch Buttons
| Button | Action |
|--------|--------|
| ◀ | Move left |
| ▶ | Move right |
| ↻ | Rotate |
| ▼ | Soft drop |
| ⬇ | Hard drop |

### Canvas Gestures
- **Tap** → Rotate
- **Swipe left/right** → Move
- **Swipe down** → Soft/hard drop
- **Swipe up** → Hard drop

### Keyboard
- **Arrow keys** → Move/rotate/soft drop
- **Space** → Hard drop
- **X** → Rotate

## Running

```bash
npx serve -s .
```

Then open http://localhost:3000 on your phone.

## License

MIT
