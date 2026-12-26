# 🪐 OrbitLock V2 — Security in Motion

### Same PIN. Different universe. Every time.

OrbitLock is an experimental authentication interface that challenges the conventional static numerical keypad through dynamic spatial randomization and planetary orbital mechanics.

Instead of entering a PIN on fixed buttons, users interact with ten independently moving numbered bubbles. Each selection transforms the interface into a miniature solar system, creating an unpredictable authentication experience.

**Remember your PIN, not its position.**

---

## ✨ Key Features

- **1,000,000 possible PIN combinations** — Ten digits, six inputs, with repetition permitted.
- **Dynamic numerical bubbles** — All ten digits move independently before authentication.
- **Randomized orbital arrangement** — Each selected digit becomes the central star, surrounded by nine independently orbiting bubbles.
- **Smudge-resistant design** — Touch locations do not consistently correspond to specific digits.
- **Uniform adaptive speed** — Orbital movement slows by 15% after each registered input, regardless of correctness.
- **Zero intermediate correctness clues** — Correct and incorrect inputs receive identical intermediate feedback.
- **Progressive lockouts** — Increasing waiting periods discourage repeated guessing.
- **Repeated-digit support** — Consecutive taps trigger a distinctive orbital reset animation.
- **Visual authentication feedback** — Successful authentication transforms the bubbles into a glowing checkmark.
- **No external dependencies** — A lightweight, standalone browser-based prototype.

---

## 🔐 Security by Design

### 1. Dynamic Spatial Randomization

Traditional numerical keypads associate each digit with a permanent screen location.

OrbitLock removes this fixed spatial relationship by randomizing the initial positions, directions and movement speeds of the numbered bubbles.

Every authentication attempt generates a different spatial arrangement, even when the same PIN is entered.

### 2. Smudge-Resistant Authentication

Traditional touchscreens can retain fingerprint patterns that may reveal frequently selected numbers.

OrbitLock reduces the usefulness of such patterns through two mechanisms:

- Continuously changing numerical positions.
- A shared central position for consecutive repeated-digit inputs, irrespective of the selected number.

A fingerprint at the center of the screen does not identify a particular digit.

**Fingerprints may remain. Their predictable association with password digits does not.**

This design aims to reduce exposure to smudge-based attacks, although controlled security testing is required to quantify its effectiveness.

### 3. Resistance to Spatial Observation

An observer cannot reliably reconstruct a PIN from physical tap locations alone because numerical positions change continuously.

However, direct observation of the selected digits remains a potential vulnerability.

### 4. No Intermediate Correctness Feedback

Authentication is evaluated only after all six digits have been entered.

Orbital transitions, movement speeds, repeated-digit animations, progress indicators and haptic feedback operate independently of individual input correctness.

An incorrect first digit produces the same intermediate behavior as a correct first digit.

### 5. Progressive Lockout Protection

OrbitLock introduces escalating waiting periods following consecutive unsuccessful authentication attempts.

| Incorrect attempts | Lockout duration |
|---:|---:|
| 1 | None |
| 2 | None |
| 3 | 30 seconds |
| 4 | 1 minute |
| 5 | 1 minute 30 seconds |
| 6 | 2 minutes |
| 7 | 2 minutes 30 seconds |
| 8 | 3 minutes |
| Each additional attempt | +30 seconds |

Failed-attempt information persists across page refreshes where browser storage is available.

Successful authentication resets the failed-attempt counter.

The current lockout mechanism is client-side and demonstrates the intended behavior rather than providing tamper-resistant security.

---

## 🔢 Password Complexity

OrbitLock V2 supports all ten numerical digits, from 0 to 9, across six input positions.

Repeated digits are permitted.

**10⁶ = 1,000,000 possible PIN combinations**

| Authentication method | Possible combinations |
|---|---:|
| Traditional 3-digit PIN | 1,000 |
| Traditional 4-digit PIN | 10,000 |
| OrbitLock V1 — Six colors, six taps | 46,656 |
| Traditional 5-digit PIN | 100,000 |
| OrbitLock V2 — Ten digits, six taps | 1,000,000 |
| Traditional 6-digit PIN | 1,000,000 |

OrbitLock V2 provides approximately **21.4 times the theoretical password space of OrbitLock V1**.

Its additional design advantage over conventional six-digit PINs is spatial unpredictability, not increased mathematical password complexity.

---

## ⚔️ OrbitLock vs. Traditional PIN

| Feature | Traditional PIN | OrbitLock V2 |
|---|---|---|
| Six-digit authentication | Yes | Yes |
| Possible combinations | 1,000,000 | 1,000,000 |
| Fixed numerical positions | Yes | No |
| Randomized spatial arrangement | No | Yes |
| Smudge resistance by design | Limited | Potentially improved |
| Independent orbital movement | No | Yes |
| Adaptive input speed | No | Yes |
| Progressive lockouts | Platform-dependent | Included in prototype |
| Animated authentication feedback | Platform-dependent | Yes |

---

## 🌌 How It Works

### Idle State

Ten numbered bubbles float independently across the screen, with randomized initial positions, directions and speeds.

### First Input

The selected bubble moves to the center of the screen. The other nine bubbles establish independent concentric orbital paths.

### Subsequent Inputs

Each newly selected number becomes the central star, reorganizing the surrounding orbital system.

### Repeated Digits

Selecting the central bubble again registers an additional PIN digit and triggers an orbital pulse animation.

### Uniform Adaptive Speed

Orbital movement slows consistently as the user progresses through authentication.

| Registered input | Relative orbital speed |
|---|---:|
| First | 85% |
| Second | 72.25% |
| Third | 61.41% |
| Fourth | 52.20% |
| Fifth | 44.37% |
| Sixth | Authentication result |

The slowdown improves usability without revealing whether any individual input is correct.

### Successful Authentication

All ten numbered bubbles converge into a glowing checkmark, accompanied by celebratory particle effects.

### Failed Authentication

The complete PIN is rejected, and the progressive lockout mechanism is applied when appropriate.

### Cancellation

Tapping outside the orbital system cancels the current authentication attempt.

---

## 🎮 Try OrbitLock

### Live Demo

https://sajjadazim.github.io/orbitlock/v2/

### Demo PIN

**2 → 7 → 0 → 0 → 8 → 3**

1. Tap the floating number 2.
2. Select number 7.
3. Select number 0 twice.
4. Continue with 8 and 3.
5. Watch the orbital system transform into a checkmark.

---

## 🎨 Visual Design — V2.2

OrbitLock combines security-inspired interaction with a playful, space-themed visual experience.

- Ten vibrant numbered bubbles.
- Glowing circular halos.
- Colorful independent orbital paths.
- Animated cosmic background.
- Slower initial movement for easier touch interaction.
- Particle-based tap feedback.
- Celebratory unlock animation.
- Real-time lockout countdown.
- Responsive mobile-friendly layout.

The interface is designed to feel less like a conventional security keypad and more like an interactive miniature universe.

---

## 🛠️ Technology

OrbitLock is built entirely using native web technologies:

- HTML5
- CSS3
- Vanilla JavaScript
- Canvas API
- Pointer Events API
- Vibration API
- LocalStorage
- RequestAnimationFrame

No frameworks. No external dependencies. No backend required for the demonstration.

---

## 🔒 Privacy

The current prototype does not require:

- Personal information
- User accounts
- Tracking cookies
- Analytics
- External API calls
- Camera or microphone access
- Location permissions

Authentication demonstrations and failed-attempt tracking operate locally within the browser.

---

## 🧭 Development Roadmap

### Security

- [x] Dynamic spatial randomization
- [x] Six-digit numerical authentication
- [x] Repeated-digit support
- [x] Uniform intermediate feedback
- [x] Progressive lockout mechanism
- [ ] Cryptographically secure randomization
- [ ] Custom PIN enrollment
- [ ] Secure credential verification
- [ ] Tamper-resistant lockout enforcement
- [ ] Independent security audit
- [ ] Empirical smudge-attack resistance testing

### User Experience

- [x] Independent planetary orbits
- [x] Adaptive movement speed
- [x] Colorful numerical bubbles
- [x] Visual authentication feedback
- [ ] Adjustable animation speed
- [ ] Accessibility modes
- [ ] Gamification and authentication challenges
- [ ] Progressive Web App support
- [ ] Native mobile integration

---

## 📜 Version History

| Version | Major developments |
|---|---|
| V1 | Color-based authentication with six moving dots |
| V2.0 | Ten numerical bubbles and one million possible PIN combinations |
| V2.1 | Enhanced animations and progressive lockout protection |
| V2.2 | Slower movement, redesigned colorful interface and improved usability |

---

## ⚠️ Security Disclaimer

OrbitLock is an experimental authentication interface and proof of concept, not a production-ready security system.
