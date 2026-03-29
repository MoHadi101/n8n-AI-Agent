<img width="1681" height="670" alt="image" src="https://github.com/user-attachments/assets/a64fb746-15e7-4d2a-b0b7-8a8902368a59" />
 - Was macht dieser Workflow?

Dieser Workflow nutzt n8n zusammen mit Ollama, um mit einer lokalen KI zu arbeiten.

- Teile im Workflow
  - Ollama 
     - Schickt Anfragen an die KI (z. B. llama3.2)
- Memory 
    -Merkt sich Infos, damit die KI sich an Dinge erinnern kann
- Was passiert hier?
   -Du sendest etwas an die KI
   -Die KI antwortet über Ollama
   -Memory hilft, sich Sachen zu merken
- Wofür kann man das nutzen?
  -Einfacher KI-Chat
  -Automationen mit KI
  -Lokale KI ohne Internet


- Wichtig
  -Ollama muss laufen (localhost:11434)
  -Ein Modell muss installiert sein (z. B. llama3.2)
