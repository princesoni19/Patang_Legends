# PATANG LEGENDS · SKY BATTLE INDIA
**Apni Patang, Apna Aasmaan!**

Unity 6.3 LTS / C# / URP • Source prototype • Landscape • Android first

This project includes original procedural geometry, two shaders, a generated celebration shout and pre-rendered Hindi labels. It requires Unity to play. The included tests run without Unity. No credentials or online service subscriptions are needed for local play.

## First run

1. Unzip and add the **Patang** folder containing Assets, Packages and ProjectSettings as a local project in Unity Hub. The pinned editor is 6000.3.30f1. Use the matching 6.3 LTS editor and install Android Build Support with the SDK, NDK and OpenJDK for Android builds.
2. Allow Package Manager to restore URP 17.3.0. Use **Input Manager (Old)** or **Both** for Active Input Handling. This prototype reads the legacy Horizontal and Vertical axes. Restart if prompted.
3. Choose **Patang → Prepare rooftop** once. This creates the renderer, URP asset, empty launch scene and build list. Use this menu in the extracted project only, since it sets project-wide build settings. An empty hierarchy before Play is expected. The runtime boot method builds the terrace.
4. Press Play in landscape at 16:9 or wider. Start with **Practice**. From Home, the top-right city button cycles scenery and resets the wind preset. The Play panel lets you tune wind before launch.
5. To try Android, switch the active build profile to Android. Use **Patang → Build Android APK** for a local build under Build/Patang.apk. Windows and iOS use the standard Build Profiles window and the same generated scene. Set signing details yourself for distribution. No binary, provisioning or signing keys are included.

## First flight

Keep the stick near centre for the first few seconds. Ease right and the kite banks under tension. Release the stick early because momentum carries it through the turn. A little Dheel gives the kite space to climb. If you let too much out, the line sags and steering loses authority. Watch the tension bar and use a short Kheench to restore control.

**Hinglish** — Pehle Practice kholo. Patang stable hone do. Thodi Dheel do aur dekho ki dor ka tension kaise badalta hai. Kheench se dor wapas aati hai. Pech mein dono dor paas aane par plus dikhega. Thumka sahi waqt par use karo. Baar-baar tap karne se asar kam hota hai.

| Action | Touch | Keyboard / controller |
|---|---|---|
| Bank and trim | Drag left pad | WASD or arrows / left stick on mapped axes |
| Dheel | Hold turquoise, slide across for strength | E / right shoulder |
| Kheench | Hold yellow, slide across for strength | Q / left shoulder |
| Thumka | Coral button or double tap | Space / button 0 |
| Camera | Tap camera label, drag in Orbit | C |
| Cycle fleet target | Tap Target | Tab |
| Offline pause | II | Esc |

Settings includes handedness, three assist strengths, sensitivity, FOV, scenery density, sound and frame caps. Controls and saved cosmetics use local PlayerPrefs. The studio saves three palettes and folds. Kanni is a single stability slider. Cosmetic colours have no competitive effect.

## What is playable in source

| Selection | Rule |
|---|---|
| Practice / Free flight | Unlimited time with relaunch after loss of altitude |
| Classic | First to two or three points against AI. A 60-second round compares durability, then height. Exact ties replay. |
| Career | Win against increasingly responsive AI from the neighbourhood to the international cup and title defence. |
| King of the Sky | Hold a moving zone alone. Contested time scores zero. Most seconds after 90 seconds wins. |
| Ring run / Kite rescue | Reach five fixed-sequence or moving aerial targets in 90 seconds. Rescue uses moving hoops as proxies for drifting kites. |
| Festival | Hold above 22 m relative to the anchor for eight steady seconds to earn a token. |
| Survival | Three losses end the run. Wind and opponent skill increase with wins. |
| Royale 20 | Offline player plus 19 AI. Three kites each. Elimination ends the local run. |
| Team 2v2 and 4v4 | Offline AI teams. Five-minute rounds. Teal allies and pink rivals. A loss awards the other team a point. |
| Private 1v1 | Two human peers over direct TCP. Equal default loadout and Jaipur wind. First to two. |

Two-kite results include a camera replay of up to the last nine seconds. The visual models use an enlarged scale at distance. Studio frames modify simulation parameters but share a folded diamond silhouette.

## Local multiplayer

Use two instances on a trusted network. Choose Private 1v1 → Host game on one device. On the second enter the host's local IPv4 address and choose Join game. For two instances on the same computer use 127.0.0.1. The room listens on TCP 39721. It accepts the first connection. Sessions are unauthenticated and unencrypted. Keep the port private. Return to the lobby to start a new room after a disconnect. No bot silently takes over.

## Verification

Run **dotnet run --project Tests -c Release** from this folder using .NET 8. The test runner shares the exact simulation and room files with Unity. It uses loopback port 39724. See TESTS.txt for the captured output and ENGINEERING.md for scope and device checks.
