# RIYA AI — Android starter (Hindi)

Yeh ek starter project hai. Ismein abhi:
- Hindi speech recognition intent (phone ki speech service par nirbhar)
- Text-to-speech response
- YouTube, WhatsApp aur Settings kholne ke basic commands

## Phone-only build (GitHub Actions)

1. GitHub par `riya-ai` repository banao.
2. Is ZIP ke andar ki sab files repository ke root mein, wahi paths rakhkar upload/commit karo.
3. Repository ka **Actions** tab kholo.
4. `Build RIYA AI APK` workflow chalao.
5. Successful run ke Artifacts section se `RIYA-AI-APK` ZIP download karo.
6. ZIP extract karke `app-debug.apk` install karo. Android agar install permission maange to prompt ko dhyan se review karo.

## Zaroori baatein
- Build workflow free GitHub Actions quota/availability ke andar hi chalega; unlimited free build guaranteed nahi.
- Public repository mein secrets, passwords, API keys ya personal data mat daalo.
- Voice recognition online service maang sakti hai; yeh app abhi fully offline nahi hai.
- Notification reading, message replies, always-listening wake word, aur AI API integration abhi is starter mein shamil nahi hain.
- APK ko install karne se pehle code review karo. Yeh debug APK hai, Play Store release build nahi.
- Release ya Play Store distribution se pehle target SDK, permission handling, signing aur current Android policies update/check karni hongi.
