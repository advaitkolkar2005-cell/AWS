Suraksha System Design
1. Architecture Overview
Suraksha utilizes a Hybrid Client-Edge Architecture. The system prioritizes local processing (Edge) for immediate safety triggers while utilizing cloud services (OpenRouter/Firebase) for high-reasoning AI and global data synchronization.
2. Technical Stack
 * Frontend: HTML5, Tailwind CSS, Lucide Icons.
 * Logic: Vanilla JavaScript with custom Router logic for SPA (Single Page Application) behavior.
 * Mapping Engine: Leaflet.js with OSM (OpenStreetMap) integration and local tile caching logic.
 * AI Integration: - Online: arcee-ai/trinity-large via OpenRouter API.
   * Offline: Local heuristic-based natural language processor.
 * Styling: iOS-style Glassmorphism (Backdrop-filter: blur, saturate).
3. Component Breakdown
3.1 The "Sentinel" Engine
The sentinel engine runs a high-frequency listener loop.
 * Voice Trigger: Listens for high-decibel patterns or specific keywords.
 * Action: If triggered, it bypasses standard UI and forces the sos-overlay.
3.2 Navigation & Routing
A custom router object manages state transitions between home, map, chat, and directory without page reloads, ensuring state (like SOS countdowns) is never interrupted.
3.3 Offline Protocol Logic
if (isOffline) {
    renderLocalMap();
    bypassAPI();
    useLocalLLM();
} else {
    fetchGlobalTiles();
    connectOpenRouter();
}

4. UI/UX Design Principles
 * Visual Hierarchy: Large, high-contrast SOS button as the primary interaction point.
 * Aesthetics: Deep indigo gradients (#0f172a to #312e81) to reduce eye strain and provide a "premium" security feel.
 * Feedback: Haptic simulation via visual pulses and CSS animations.
5. Security Model
 * Privacy: User data is stored in the Profile Modal locally and synced only via encrypted Firebase channels during "Online" status.
 * Auth: Initial authentication ensures only the authorized 
