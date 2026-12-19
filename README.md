# Jenkins Pipeline Script Generator

**#buildwithvinit**

Har Jenkins user ki sabse common problem: pipeline script me tool ke naam
(`jdk`, `maven`, `sonar-scanner`) uske apne Jenkins ke tool naamo se match
nahi karte, aur build pehle hi stage par fail ho jata hai.

Ye generator wahi problem khatam karta hai.

## Kaise use karein

1. Apne Jenkins ke exact tool naam bharo — JDK, Maven, SonarQube Scanner
2. SonarQube server ka naam, project key/name bharo
3. Git repo URL aur branch bharo
4. Docker credential ID (sirf ID, password kabhi nahi), Docker Hub
   username aur image naam bharo
5. App port, replicas, NodePort set karo
6. Jo stages chahiye woh on rakho — SonarQube, Quality Gate, Docker,
   Kubernetes
7. **Generate Script** dabao, Copy karo, Jenkins pipeline me paste karo

## Script ki khaas baatein

- Exact wahi naam script me jate hain jo tumne bhare hain
- `pom.xml` aur `Dockerfile` subfolder me ho to script khud dhoondh leti hai
- Kubernetes Deployment + Service YAML script ke andar hi hai
- Quality Gate ke liye SonarQube webhook zaroor banao:
  `http://YOUR_JENKINS_IP:8080/sonarqube-webhook/`
- Password script me kabhi nahi hota — sirf credential ID hoti hai

## Live link

GitHub Pages par deploy hai — link repo ke About section me milega.

---

Made by **Vinit Shimpi**
LinkedIn: https://www.linkedin.com/in/vinit-shimpi-7a432b436/
GitHub: https://github.com/vinitshimpi4-cell
#buildwithvinit
