# Project Flow Design — <PROJECT TITLE>

## 1. Team and Title Details
- **Project title:** <PROJECT TITLE>
- **Team members:**
  - Alice — @alice-github — Overview, Flow
  - Bob — @bob-github — Assets, Images
  - Sadat — @sadat — UI, Usage

## 2. Overview of the project
A short description (2–4 sentences):  
<Write a short story / objective here>.  
**Target platform:** (e.g., Web / Mobile / PC)  
**Visual style:** (e.g., Minimal, Cartoon)  
**Audio style:** (e.g., Background music + click SFX)

## 3. Project flow screens and flow
**Screens:**  
- Homepage  
- Main Menu  
- Login / Register  
- Gameplay / Main Activity  
- Settings / Options  
- Credits / Exit

**Flow (simple):**  
Homepage → Main Menu (click "Menu")  
Main Menu → Login (click "Login")  
Login → Gameplay (on success)  
Gameplay → Pause (press Esc) → Resume / Quit → Credits

![Screen flow diagram](images/flowchart.png)

## 4. User Interface
**Homepage:** logo top-left, Start button center, View Hall of Fame link bottom.  
**Main Menu:** Buttons: Start, Options, Hall of Fame, Quit. Clicking Start → confirm → Gameplay.  
**Gameplay:** HUD: Score (top-right), Lives (top-left). Sounds: `click.wav` for button, `explosion.mp3` for enemy death.

## 5. Usage (mechanics / rules / events)
- **Login:** check username & password; success → load user profile; failure → show error message "Invalid login".  
- **Legal checkout (example):** items in cart > 0, payment accepted → order confirmed with receipt.  
- **Gameplay action example:** Press "space" to jump; if collides with enemy → lose 1 life.

## 6. Assets
- `logo.png` — main logo (512×512)  
- `background.png` — main menu background  
- `flowchart.png` — screen flow diagram  
- `bg_music.mp3` — background music loop  
- `click.wav` — button click sound

---

**Contributed by:** Sadat (GitHub: @sadat) — 2025-09-17 — Added UI and Usage sections.