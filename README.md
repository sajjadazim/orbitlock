# 🪐 OrbitLock — Security in Motion

### Same password. Different universe. Every time.

OrbitLock is an experimental authentication interface that reimagines the traditional lockscreen through dynamic, color-based authentication and planetary orbital mechanics.

Instead of entering numbers on a static keypad or drawing a predictable pattern, users authenticate by interacting with six independently moving colored dots. Every authentication attempt creates a different spatial arrangement, while the user's secret color sequence remains unchanged.

**Remember the colors. Not their positions.**

---

## ✨ Key Features

- **46,656 possible combinations** — Six colors, six taps, with repeated colors permitted.
- **No static keypad** — Randomized movement eliminates fixed input positions.
- **Dynamic orbital mechanics** — Each selected dot becomes a central star, surrounded by five independently orbiting planets.
- **Unpredictable orbital arrangements** — Orbital order is determined by the spatial positions of the dots at the moment of selection.
- **Uniform adaptive speed** — Orbital movement slows by 15% after each registered tap, independently of password correctness.
- **Zero intermediate correctness clues** — Correct and incorrect inputs receive identical intermediate feedback.
- **Repeated-color authentication** — Consecutive taps on the same color trigger an orbital expansion animation.
- **All-or-nothing verification** — Authentication is evaluated only after the sixth input.
- **Intuitive cancellation** — Tap outside the orbital system to restart an authentication attempt.
- **Visual and haptic feedback** — Fluid animations and vibration on supported devices.
- **Offline compatibility** — No external libraries, servers or internet connection required after obtaining the HTML file.

---

## 🔐 Security by Design

### Dynamic Spatial Authentication

Traditional PIN interfaces rely on fixed input positions. OrbitLock introduces randomized spatial positioning, reducing the usefulness of observing or memorizing physical tap locations.

The same password can produce different interaction paths across authentication attempts.

### No Intermediate Correctness Feedback

OrbitLock does not reveal whether individual password entries are correct.

Orbital transitions, adaptive speed, repeated-color animations, progress indicators and haptic feedback operate independently of password correctness.

Even when the first five inputs are incorrect, the interface behaves according to the same rules.

### Uniform Adaptive Speed

| Registered input | Relative orbital speed |
|---|---:|
| First | 85% |
| Second | 72.25% |
| Third | 61.41% |
| Fourth | 52.20% |
| Fifth | 44.37% |
| Sixth | Authentication result |

The slowdown improves usability without providing intermediate correctness information.

### Password Complexity

With six available colors, six inputs and repetition permitted:

**6⁶ = 46,656 possible passwords**

| Authentication method | Possible combinations |
|---|---:|
| Traditional 4-digit PIN | 10,000 |
| OrbitLock without repetition | 720 |
| OrbitLock with repetition | 46,656 |
| Traditional 6-digit PIN | 1,000,000 |

OrbitLock offers approximately 4.67 times as many possible combinations as a traditional four-digit PIN, assuming all combinations are available.

Combination count alone does not determine real-world security.

---

## 🎮 Try OrbitLock

Open the live demo through this repository's GitHub Pages website.

### Demo password

🔵 → 🟡 → 🟡 → 🔴 → 🟢 → 🟣

**Blue → Yellow → Yellow → Red → Green → Purple**

1. Observe the six randomly moving colored dots.
2. Tap the blue dot to initiate authentication.
3. Tap the yellow dot twice.
4. Continue with red, green and purple.
5. Watch the dots assemble into a glowing checkmark.

To cancel an attempt, tap outside the outermost orbit.

An incorrect sequence automatically resets the authentication process.

---

## 🌌 How It Works

### Idle State

Six colored dots move independently across the screen in randomized directions.

### Authentication State

Selecting a dot transforms it into the central star. The remaining five dots establish individual circular orbital paths based on their spatial positions.

Each subsequent selection changes the central star and reorganizes the orbital system.

### Repeated Input

Selecting the central star again registers another password entry. The surrounding orbits briefly expand and settle, providing visual confirmation.

### Successful Authentication

All six dots converge into a glowing checkmark.

### Failed Authentication

The interface rejects the complete sequence and returns to its randomized idle state.

---

## 🛠️ Technology

OrbitLock is built using lightweight, native web technologies:

- HTML5
- CSS3
- Vanilla JavaScript
- Canvas API
- Pointer Events API
- Vibration API, where supported
- RequestAnimationFrame

No frameworks. No external dependencies. No backend required for the demonstration.

---

## 🚀 Run Locally

Download the `index.html` file from this repository and open it in a compatible desktop browser.

Alternatively, clone the repository and open the HTML file locally.

For mobile devices, particularly iPhones, using the hosted GitHub Pages version is recommended.

---

## 🔒 Privacy

The current prototype does not require:

- User accounts
- Personal information
- Analytics
- Tracking cookies
- External API calls
- Camera or microphone access
- Location permissions

The authentication demonstration runs locally within the browser.

---

## 🧭 Future Roadmap

- [ ] Custom password enrollment
- [ ] Secure credential storage and verification
- [ ] Failed-attempt limits and progressive lockouts
- [ ] Biometric authentication integration
- [ ] Colorblind-friendly symbols and accessibility modes
- [ ] Customizable orbital speeds
- [ ] Configurable password lengths
- [ ] Progressive Web App support
- [ ] Native mobile application
- [ ] Operating-system authentication integration
- [ ] Independent security and usability testing

---

## ⚠️ Security Disclaimer

OrbitLock is an experimental authentication interface and proof of concept.

The current implementation is not a production-ready security system. The demonstration password and verification logic are visible in the client-side source code.

Randomized positioning reduces reliance on fixed tap locations but does not prevent an observer from identifying the selected colors. Production implementation would require secure credential verification, brute-force protection, operating-system integration and independent security testing.

Do not use the current prototype to protect sensitive information.

---

## 💡 The Vision

Authentication has remained largely static for decades.

OrbitLock explores a different possibility: an authentication experience where the secret remains constant, but the interface never stands still.

By combining motion, randomness, color recognition and intuitive interaction, OrbitLock aims to explore a more dynamic and engaging approach to digital authentication.

---

**OrbitLock — Security in Motion.**

*Your password stays the same. Your universe doesn't.*
