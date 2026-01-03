# Setup Guide

## Quick Start

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Start Development Server**
   ```bash
   npm run dev
   ```
   The game will be available at `http://localhost:3000`

3. **Build for Production**
   ```bash
   npm run build
   ```
   Output will be in the `dist/` directory.

## PWA Icons

The PWA manifest references icon files that need to be created:
- `icon-192.png` (192x192 pixels)
- `icon-512.png` (512x512 pixels)

You can create these using any image editor or online tool. Place them in the `public/` directory.

For quick testing, you can use placeholder images or generate them using:
- [PWA Asset Generator](https://github.com/onderceylan/pwa-asset-generator)
- [RealFaviconGenerator](https://realfavicongenerator.net/)

## Mobile Testing

### Local Network Testing
1. Find your local IP address
2. Access the game via `http://YOUR_IP:3000` on your mobile device
3. Ensure both devices are on the same network

### Production Deployment
Deploy to:
- **GitHub Pages**: Use `npm run build` and push `dist/` to gh-pages branch
- **Netlify**: Connect your repo, set build command to `npm run build`, publish directory to `dist`
- **Vercel**: Similar to Netlify, automatic deployment

## Browser Compatibility

- **Chrome/Edge**: Full support
- **Firefox**: Full support
- **Safari**: Full support (iOS 11.3+)
- **Mobile Browsers**: Tested on Chrome Mobile, Safari Mobile

## Performance Tips

- The game targets 60 FPS on modern mobile devices
- If performance is poor, check:
  - Device has WebGL support
  - No other heavy apps running
  - Browser is up to date
  - Try reducing enemy count in `GameModes.ts`

## Troubleshooting

### Game doesn't start
- Check browser console for errors
- Ensure all dependencies are installed
- Verify canvas elements exist in HTML

### Controls not working
- Ensure you're testing on a touch device or using browser dev tools touch simulation
- Check that `controls-overlay` canvas exists

### AI not adapting
- Check IndexedDB is enabled in browser
- Verify AI update interval in `Game.ts` (default: 0.5s)
- Check browser console for errors

### Build errors
- Clear `node_modules` and reinstall: `rm -rf node_modules && npm install`
- Check Node.js version (18+ required)
- Verify TypeScript version compatibility

