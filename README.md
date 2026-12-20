# DevOps Server Down Checklist 🛠️

Server down hai aur tum seedha restart maar rahe ho? Ruko!

## Pehla rule
Restart se server up ho jayega, lekin asli wajah gayab ho jayegi — kal phir down hoga.

## Checklist
1. **Logs pehle:** Docker hai to `docker logs <container>`, Kubernetes hai to `kubectl logs <pod>`, warna `tail -f app.log`
2. **Error padho:** error khud bolega main yahan hoon
3. **Resources dekho:** CPU, memory, disk full to nahi?
4. **Recent change:** last deploy/config change kya tha?
5. **Network/DB:** database aur dusri services chal rahi hain?
6. **Wajah mile, tab restart karo**
7. **Note karo:** wajah aur fix likh lo, agli baar kaam aayega

## Interview mein
Sawal: Production down ho to pehla step kya?
Jawab: Restart nahi — LOGS. Wajah dhundo, phir fix karo.

## License
MIT

Rahul Rawat — Instagram @rahul__rawat_
