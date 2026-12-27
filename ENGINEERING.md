# Engineering handoff

## What the build verifies

The simulation, match and transport code compiles and runs under .NET 8. A separate compilation checked all runtime C# against UnityEngine 2021.3.33 reference assemblies. That check catches C# and API errors in the files under Code and Display. It excludes the Editor setup and HLSL. The target Unity 6.3 editor, Android toolchain and devices were unavailable for import, shader compilation, visual QA, network play between devices or profiling. All FPS options are caps. The recorded match times are simulation time.

## Code map

- **Flight.cs** integrates translation and reduced pitch and bank dynamics at 60 Hz with four substeps. Inputs modify reel speed and torque. They never assign a destination or attitude. Relative flow is the vector wind minus velocity. Dynamic pressure times area scales lift and drag. Lift acts perpendicular to flow and drag follows it. The pressure and bridle lever arms are scalar pitch approximations. Mass, area, trim and stabilisation vary the response.
- **Rope** uses fourteen Verlet spans, gravity, wind and alternating distance projections. A one-sided spring and damper from anchor to centre drives overall tension. The simulated intermediate particles contribute to crossing tests and appearance. They do not feed local tension waves back into the body. This is a deliberate simplified coupling. Full rigid-body yaw, distributed bridle forces, aeroelastic deformation and calibrated stalls remain research and playtest work.
- **Arena.cs** computes swept bounds and closest points in 3D. The fictional contact radius is 0.52 simulation metres, deliberately larger than the rendered line. Sampling is adaptive and bounded, so arbitrarily fast contacts are not guaranteed. Angle, motion and time scale damage. Tension control, bank, relative reel motion, burst phase and fatigue determine how it is divided. Both opponents use the same attack model. There is no random winner. AI commands have delayed updates and deterministic errors.
- **Fleet.cs** runs all flyers through the same integrator and filters friendly contact. A broad phase rejects many separated pairs. It assumes limited lateral cable sag. Twenty-kite CPU cost and missed edge contacts require device profiling. Respawn delay grants brief symmetric contact immunity. Royale ends locally upon elimination, without a spectator feed.
- **Game, HUD, Replay and Rooftop** bridge simulation snapshots to the presentation. Two custom URP shaders render folded paper, shaded architecture and a gradient sky. Eight seeded scenes vary palettes, heights, background features, kite density and wind. These are shared low-poly environment studies. The procedural avatar has a rotating reel. The UI uses immediate-mode drawing and pre-shaped Hindi heading textures. Several settings, objectives and results remain English.
- **Room.cs** sends 17-byte sequenced client commands. The host runs both flight models, weather, contact and scoring. Every third step a 184-byte snapshot carries both rigid states, round clock, result and contact. This is about 3.7 kB/s downstream plus 1.0 kB/s upstream at 60 Hz before transport overhead. Guest prediction restores host state and reapplies pending inputs. Intermediate cable points are reconstructed locally and rendering smooths positions. The host remains trusted. TCP stalls, connection errors or process suspension can interrupt play. The prototype lacks lag compensation, client authentication, region selection and reconnect support.

## Networking decision

The direct TCP harness keeps the core testable without a vendor account. For a public competitive service, prefer **Photon Fusion in dedicated server mode**. Its network input history and resimulation fit the flight integrator. Unity Netcode for GameObjects offers anticipation, and the team would have to implement a full rollback loop. Fusion requires a separate server deployment, licensing evaluation and capacity testing. Neither SDK is bundled. This selection is a production recommendation.

1. Put authoritative Arena and Fleet state in headless sessions. Give clients only input authority. Separate account identity and outfit data from match inputs.
2. Capture reel, angular state, input cooldown, cable history and wind tick for rollback. Retain particles on the server. Send infrequent cable control points only if measured drift affects readability.
3. Test delayed and reordered input against a bounded historical contact window. Publish only confirmed scores. Add result receipts, duplicate protection, season IDs and reconnection tickets before ranked play.
4. Schedule private rooms, lobby codes, regional matchmaking and invitations through a backend. Never let a client submit earned currency or rating. There is no host migration requirement for a dedicated instance. Use service recovery and explicit abort handling.
5. For ranked seasons use a provisional placement period, equal equipment and Bronze, Silver, Gold, Platinum, Diamond, Master, Grandmaster and Patang Legend divisions. Keep local PlayerPrefs out of competitive rankings.

Design references

- https://mp-docs.dl.it.unity3d.com/netcode/current/advanced-topics/client-anticipation/
- https://doc.photonengine.com/fusion/v2/manual/input/player-input
- https://doc.photonengine.com/fusion/v2/manual/network-topologies
- https://unity.com/releases/editor/whats-new/6000.3.30f1

## Release gates and outstanding work

1. Import into the target editor, run Prepare rooftop, check missing shader variants and test Android ARM64, iOS and Windows builds separately. Verify that the shout, sky, two-sided kites, anchor and control labels render or play correctly. Check generated voice pronunciation with a Gujarati speaker.
2. Validate simultaneous drag, reel and tap across aspect ratios and cutouts. Verify camera framing during a dive, quick turns and replay. Test the swapped layout and controller profiles. Complete localisation, gestures, gyroscope, haptics, control layout editing and motion accessibility.
3. Measure frame time, thermal throttling, memory and draw calls on actual devices during twenty-kite matches. Aim for 16.7 ms at 60 FPS and 33.3 ms at 30 FPS. Replace immediate-mode HUD allocations, pool scenery and validate rope detail reductions before claiming sustained performance.
4. Expand distinct architecture, riverside detail, traffic, birds, crowds, character rigs, hand animation, celebration effects and soundscapes. Polish the rescue combo, challenge set, city tournaments and festival calendar. Add match history, deeper AI tactics and training feedback.
5. Build and test dedicated multiplayer before offering public or ranked play. Add secure accounts, leaderboards, season rewards and reconnect testing under loss and jitter. Test 20 independent devices and sustained server load. The local room is suitable only for controlled tests.
6. The local studio uses fixed selections. No free-text upload, gallery or moderation service exists. Add layer editing, reporting and moderation before sharing designs. Coins and tokens currently accumulate locally. There is no store, purchase flow, ad SDK or paid advantage.
