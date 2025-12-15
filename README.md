=====================================

AI NPC FIRST-PERSON GAME by Unity6.2

=====================================

This project is a first-person Unity game featuring intelligent NPCs
that players can interact with through text-based dialogue.

NPCs support navigation, interaction, AI-powered chat, dialogue UI,
quest triggers, and voice feedback.

--------------------------------------------------
FEATURES
--------------------------------------------------

- First-person player controller
- NavMesh-based NPC movement (patrol / stop / resume)
- NPC faces player during conversations
- “Press E to Talk” interaction system
- Dialogue UI using TextMeshPro
- Press E to continue dialogue
- Dialogue choices
- Player movement locked during dialogue
- AI-powered NPC chat (OpenAI API)
- Short-term conversation memory
- NPC voice sound effects (blips / beeps)
- Simple quest trigger system

--------------------------------------------------
CONTROLS
--------------------------------------------------

Move: WASD
Look: Mouse
Interact / Talk: E
Continue Dialogue: E
Exit Dialogue: Esc

--------------------------------------------------
PROJECT STRUCTURE
--------------------------------------------------

Assets/

 ├── Scripts/
 
 │    ├── Player/
 
 │    │    ├── FPSController.cs
 
 │    │    ├── PlayerInteract.cs
 
 │    │    └── PlayerLock.cs
 
 │    ├── NPC/
 
 │    │    ├── NPCGuardAI.cs
 
 │    │    ├── NPCDialogue.cs
 
 │    │    ├── NPCGeneralChat.cs
 
 │    │    ├── NPCLookAt.cs
 
 │    │    └── NPCVoice.cs
 
 │    ├── UI/
 
 │    │    └── DialogueUI.cs
 
 │    ├── AI/
 
 │    │    └── OpenAIResponsesClient.cs
 
 │    └── QuestManager.cs
 
 ├── Audio/
 
 │    └── npc_blip.wav
 
 └── Scenes/

--------------------------------------------------
REQUIREMENTS
--------------------------------------------------

- Unity6.2 
- Packages:
  - Input System
  - AI Navigation
  - TextMeshPro
  - Newtonsoft JSON

--------------------------------------------------
SETUP 
--------------------------------------------------

1. Bake a NavMesh using NavMeshSurface.
2. Place NPCs on the baked NavMesh.
3. Assign required components to NPCs:
   - Collider
   - NavMeshAgent
   - NPCDialogue
   - NPCGeneralChat
   - NPCVoice
   - NPCLookAt
   - AudioSource (Play On Awake OFF)
4. Configure DialoguePanel UI and assign references.
5. Add OpenAI API key to OpenAIResponsesClient.
6. Press Play and interact with NPCs.

--------------------------------------------------
NPC VOICE SETUP
--------------------------------------------------

- Import short sound clips (0.05–0.2 seconds).
- Example keywords:
  blip, beep, chirp, robot sound
- Assign clips to:
  NPCVoice → Talk Clips

--------------------------------------------------
IMPORTANT NOTES
--------------------------------------------------

- ChatGPT Plus does NOT include API credits.
- OpenAI API requires billing enabled.
- Do NOT ship API keys in public builds.
- Use a server proxy for production games.

--------------------------------------------------
TESTING CHECKLIST
--------------------------------------------------

- NPC stops moving when dialogue starts
- Player cannot move during dialogue
- Dialogue UI appears and closes correctly
- AI responds to text input
- NPC resumes movement after dialogue
- Voice sounds play during dialogue

--------------------------------------------------
FUTURE IMPROVEMENTS
--------------------------------------------------

- Typewriter text animation
- NPC animations and lip-sync
- Save / load system
- Multiple NPC personalities
- Server-side AI proxy
- Voice-to-text input

--------------------------------------------------
LICENSE
--------------------------------------------------

This project is provided for educational and personal use.
All third-party assets and APIs follow their respective licenses.

