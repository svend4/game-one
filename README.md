# TetriCross (ТетриКросс)

![TetriCross](https://img.shields.io/badge/language-Kotlin-7F52FF?logo=kotlin) ![Android](https://img.shields.io/badge/platform-Android-3DDC84?logo=android) ![Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?logo=jetpackcompose) ![License](https://img.shields.io/badge/license-GNU%20AGPL%20v3-blue)

**TetriCross** is an innovative **word puzzle game that merges Tetris mechanics with crossword puzzles**—designed specifically for families, seniors, children, and classic arcade enthusiasts. The game masterfully blends strategic block-dropping gameplay with educational word discovery, all wrapped in an accessible, paper-textured, family-friendly interface.

**Play at your own pace:** puzzle mode has no timer, slow mode features gentle gravity, and arcade mode delivers heart-pounding speed with intelligent helper mechanics that prevent frustration.

---

## 🎮 Gameplay Overview: "Slow Crossword → Puzzle → Line Vanish"

### Game Cycle Architecture

TetriCross follows an elegant three-stage gameplay loop that keeps both casual and competitive players engaged:

1. **🧩 Slow Crossword Stencil (Template)**
   - A word puzzle appears at the bottom of the board, displayed as a **stencil template** with hidden letters (masked by `?`) in golden slots
   - Puzzles come as either:
     - **Single horizontal word** (3–8 letters with 1–2 hidden slots)
     - **Cross pattern (✚)** pairing two words (horizontal + vertical with shared intersection letter)
   - In **1-Tile Kids Mode**, the expected letter is always visible inside the golden slot

2. **🌿 Self-Paced Puzzle Assembly**
   - **🌿 Puzzle Mode (No Timer)**: Pieces never fall automatically; take as much time as you need
   - **🐢 Slow Mode (2600ms per row)**: Gentle gravity with high-tower protection for peaceful play
   - **⚡ Arcade Mode**: Fast-paced tetromino falling with dynamic difficulty and emergency assistance
   - **🧒 1-Tile Kids/Senior Mode**: Single letters drop one at a time with the expected letter always visible

3. **🎉 Unified Line-Clearing & Word Celebration**
   - The moment all hidden slots in a word are **physically filled with correct letters** on the board, the word triggers automatically:
     - ✨ **Celebratory particle shower** (confetti, animated celebration)
     - 🎵 **Optional text-to-speech reading** of the word and fun fact
     - 📋 **Line clears** (similar to Tetris, with smart block-shifting)
     - 📖 **Word unlocks in the Family Encyclopedia Album**
   - Remaining blocks above the cleared line intelligently **shift to the sides** to maintain access to open slots

### Help & Tower Protection System

**🤝 NoProgressHelp (Gentle Assistance)**
- If a stencil slot becomes blocked from above AND 3 moves pass without progress, OR if the tower reaches a critical height (`y ≤ 4`):
  - The game automatically **clears a vertical path** to the blocked slot by shifting nearby blocks
  - Sends a **helper piece with the correct letter** to the bottom edge

**🛡️ High Tower Warning & Critical Protection**
- **High Tower Zone (`y ≤ 4`)**: Yellow warning banner appears: *"The tower is close to the top. Complete the word or undo the move"*
  - In family modes (Puzzle, Slow): `NoProgressHelp` triggers immediately if a slot is blocked
  - In Arcade mode: Warning shows alongside help, non-blocking
- **Critical Zone (`y ≤ 2`)**: 
  - Family modes: Attempts to relocate blocks to safe cells. If impossible, **removes at most one top row** while preserving stencil letters and anchor letters
  - Arcade mode: Triggers `NoProgressHelp` first (if applicable), then `Crossword Rescue` on first touch, `Game Over` on second

---

## 👨‍👩‍👧‍👦 Family & Senior-Friendly Features

TetriCross was engineered from the ground up for multi-generational play:

### Accessibility & Comfort
- **🔊 Voice Synthesis (TTS)**: Read riddles, words, and fun facts aloud to seniors and children
  - Proper Russian grammatical inflection (e.g., "5 букв" not "5 буквы")
  - Android 11+ integration via system TTS engine
- **📰 Paper Theme**: Warm, high-contrast journal-like color palette inspired by classic crossword books
- **👓 Large Font Mode**: Enhanced font sizes (16–17sp) and oversized touch targets (≥48dp) for comfortable interaction
- **↩️ Undo Move**: Rewind up to 8 moves instantly to correct mistakes

### Educational & Engagement Features
- **💡? Honest Hint**: Reveal the hidden letter in one golden slot for 1 hint charge
- **🧲 Magnet Assist**: Help place a letter without resetting combos or hint charges
- **📖 Family Encyclopedia Album**: Each solved word unlocks an educational fun fact covering Russian culture, nature, cooking, fairy tales, and history
- **☀️ Daily Word Challenge**: One special word per calendar day with bonus points; prevents point farming
- **🎁 Gift Words**: Create custom puzzles for family members; gifted words don't auto-unlock the encyclopedia (only earned words do)

### Save & Score Management
- **🏆 Instant Score Save**: "Complete & Save Score" button available on top bar and pause menu at any time
- **Leaderboard**: Track high scores across all game modes and pace settings
- **Game State Persistence**: Automatically save and restore mid-game progress via database

---

## 🚀 Quick Start Guide

### Prerequisites
- **Android 7.0 (API 24) or higher** (minimum SDK 24, target SDK 36)
- **Java 11** or higher for development
- **Kotlin** 1.9.0+
- **Gradle** 8.0+

### Installation from Source

1. **Clone the Repository**
   ```bash
   git clone https://github.com/svend4/game-one.git
   cd game-one
   ```

2. **Install Dependencies** (automatic with Gradle)
   ```bash
   ./gradlew build
   ```

3. **Build Debug APK**
   ```bash
   ./gradlew :app:assembleDebug
   ```
   The APK will be available at: `app/build/outputs/apk/debug/app-debug.apk`

4. **Install on Device or Emulator**
   ```bash
   ./gradlew :app:installDebug
   ```

5. **Run Unit Tests**
   ```bash
   ./gradlew :app:testDebugUnitTest
   ```

6. **Build Release APK** (requires keystore configuration)
   ```bash
   ./gradlew :app:assembleRelease
   ```

### Environment Setup (Optional: Gemini AI)

If using Gemini API for puzzle generation or AI features:

1. Copy the example environment file:
   ```bash
   cp .env.example .env
   ```

2. Add your Gemini API key:
   ```
   GEMINI_API_KEY=your_actual_key_here
   ```

3. The Secrets Gradle Plugin will automatically inject it at runtime (AI Studio users)

---

## 💻 Usage Examples

### Starting a Game

**Puzzle Mode (No Timer)**
```kotlin
// In GameViewModel
paceMode = PaceMode.PUZZLE_STEP  // No gravity, pieces wait for your move
```

**Slow Mode (Family-Friendly)**
```kotlin
paceMode = PaceMode.COZY  // 2600ms per row, high-tower protection
isSingleTileMode = false  // Standard tetrominoes
```

**Arcade Mode (Speed Challenge)**
```kotlin
paceMode = PaceMode.ARCADE  // Fast gravity, combo multipliers, quick reflexes
```

**Kids/Senior 1-Tile Mode**
```kotlin
isSingleTileMode = true  // Single letters drop one at a time
```

### Game Interaction Examples

#### Moving & Rotating Pieces

```kotlin
// In GameEngine (core logic)
// Swipe left/right to move piece horizontally
fun moveActivePiece(direction: Int) {
    activePiece = activePiece?.copy(x = activePiece.x + direction)
}

// Swipe down or tap for soft drop
fun softDropActivePiece() {
    // Moves piece down one row; gravity doesn't bypass this
}

// Rotate piece (up swipe or rotation button)
fun rotateActivePiece(clockwise: Boolean) {
    activePiece = activePiece?.copy(rotation = newRotation)
}

// Tap hold piece (reserve for next move; once per turn)
fun holdActivePiece() {
    // Swaps current piece with held piece (if available)
    canHoldThisTurn = false  // Can't hold again this turn
}
```

#### Word Completion & Celebration

```kotlin
// Automatic trigger when stencil slots are filled
fun checkStencilCompletion() {
    if (stencilSlots.all { it.isMatched }) {
        // Trigger word completion
        celebrationTriggerTick++  // Confetti & particle effects
        currentScore += wordBonusPoints
        unlockedWordsSet = unlockedWordsSet + questWord.word
        clearCompletedLines()
    }
}

// Manual word entry (optional alternate completion)
fun solveActiveStencilByWord(input: String) {
    if (input.uppercase() == questWord.word) {
        checkStencilCompletion()
        // Apply hint charge penalty if no Magnet used
    }
}
```

#### Using Help & Hints

```kotlin
// Use a Hint Charge to reveal one slot
fun revealHintSlot() {
    if (freeHintCharges > 0) {
        stencilSlots = stencilSlots.map { slot ->
            if (slot == targetSlot) slot.copy(isHintRevealed = true)
            else slot
        }
        freeHintCharges--
    }
}

// Use Magnet (no hint charge, no combo penalty)
fun useMagnetToPlaceLetter() {
    // Helper piece queued with correct letter
    isHelpPieceActive = true
}

// Undo last move (up to 8 moves)
fun undoLastMove() {
    if (canUndo && moveHistory.isNotEmpty()) {
        val previousState = moveHistory.removeLast()
        restoreBoardState(previousState)
    }
}
```

#### Switching Game Modes

```kotlin
// Toggle Paper Theme
isPaperTheme = !isPaperTheme

// Switch language (Russian ↔ English)
isRussian = !isRussian
engine.isRussian = isRussian
generateNewTargetWords()

// Enable Large Font Mode
isLargeFontMode = true

// Switch between Crossed Stencil (✚) and Single Word
isCrossedStencilMode = !isCrossedStencilMode
generateNewTargetWords()
```

#### Creating Custom Family Words

```kotlin
// Add a custom puzzle word (3–8 letters, family-only)
fun addCustomFamilyWord(word: String, riddle: String) {
    if (word.length in 3..8 && word.all { it.isRussianLetter() }) {
        val customWord = WordDefinition(
            word = word,
            definition = riddle,
            isCustomFamilyWord = true
        )
        Dictionary.customFamilyWords.add(customWord)
        repository.saveCustomWord(customWord)
    }
}

// Delete custom word
fun deleteCustomWord(word: String) {
    Dictionary.customFamilyWords.removeIf { it.word == word }
    repository.deleteCustomWord(word)
}
```

### UI Integration Example

```kotlin
@Composable
fun GameScreenIntegration() {
    val gameViewModel: GameViewModel = viewModel()
    
    // Board rendering with current state
    BoardView(
        engine = gameViewModel.engine,
        activePiece = gameViewModel.activePiece,
        boardStateTick = gameViewModel.boardStateTick,
        onPieceMove = { dx, dy -> gameViewModel.moveActivePiece(dx, dy) }
    )
    
    // Riddle card at top
    RiddleHeaderCard(
        questWord = gameViewModel.questWord,
        secondaryQuestWord = gameViewModel.secondaryQuestWord,
        onSpeak = { gameViewModel.speakRiddle() }
    )
    
    // Score & game info
    GameInfoBar(
        score = gameViewModel.currentScore,
        combo = gameViewModel.comboCount,
        hints = gameViewModel.freeHintCharges,
        pace = gameViewModel.paceMode
    )
}
```

---

## 🏗️ Architecture & Design Overview

### Project Structure

```
game-one/
├── app/
│   ├── build.gradle.kts                    # App-level dependencies & build config
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/
│   │   │   │   ├── MainActivity.kt         # Entry point, navigation bridge
│   │   │   │   ├── ui/
│   │   │   │   │   ├── screens/
│   │   │   │   │   │   ├── GameScreen.kt           # Main gameplay UI
│   │   │   │   │   │   ├── MenuScreen.kt           # Menu & settings
│   │   │   │   │   │   ├── LeaderboardScreen.kt    # High scores
│   │   │   │   │   │   └── FamilyFeaturesModals.kt # Dialogs & modals
│   │   │   │   │   └── theme/
│   │   │   │   │       ├── Color.kt       # Paper & Dark themes
│   │   │   │   │       ├── Type.kt        # Font definitions
│   │   │   │   │       └── Theme.kt       # Material 3 theme setup
│   │   │   │   ├── game/
│   │   │   │   │   ├── GameEngine.kt      # Core game logic & physics
│   │   │   │   │   ├── GameViewModel.kt   # State management & lifecycle
│   │   │   │   │   └── Dictionary.kt      # Word definitions & metadata
│   │   │   │   └── data/
│   │   │   │       └── database/
│   │   │   │           ├── GameDatabase.kt        # Room DB setup
│   │   │   │           ├── GameDao.kt             # Data access layer
│   │   │   │           ├── GameRepository.kt      # Business logic layer
│   │   │   │           ├── HighScoreEntity.kt     # Leaderboard entity
│   │   │   │           ├── SavedGameEntity.kt     # Game state entity
│   │   │   │           └── CustomFamilyWordEntity.kt  # Custom words
│   │   │   └── res/
│   │   │       ├── values/                # Strings, colors, dimens
│   │   │       ├── mipmap-*/              # App icons (all densities)
│   │   │       └── xml/                   # Preferences, manifests
│   │   ├── test/java/                     # Unit tests (Robolectric, JUnit)
│   │   └── androidTest/java/              # Instrumentation tests (Espresso)
│   └── build/                             # Build artifacts (auto-generated)
├── gradle/                                # Gradle wrapper
├── build.gradle.kts                       # Root build config
├── settings.gradle.kts                    # Module configuration
├── gradle.properties                      # Gradle runtime properties
├── .env.example                           # Gemini API key template
├── metadata.json                          # Project metadata (AI Studio)
└── README.md                              # Original documentation
```

### Core Architectural Patterns

#### 1. **Game Engine (GameEngine.kt)**
- **Purpose**: Encapsulates all game logic (physics, stencil placement, line clearing, scoring)
- **Key Classes**:
  - `GameCell`: Represents a single board cell with letter, color, and metadata
  - `ActivePiece`: Current falling tetromino or single tile with position and rotation
  - `StencilSlot`: A golden puzzle slot with expected letter, hint state, and matching status
  - `TetrominoShapes`: Static factory for 7 tetromino types (I, O, T, S, Z, J, L) + single-tile mode
- **Core Methods**:
  - `generateNewTargetWords()`: Selects next word(s) based on theme/language
  - `placeCrosswordStencilOnBoard()`: Positions stencil template at board bottom
  - `stepGameCycle()`: Single game tick (gravity, collision, helper mechanics)
  - `checkCompletedLines()`: Clears full rows, applies cascading physics
  - `checkStencilCompletion()`: Verifies word matches and triggers celebrations

#### 2. **Game View Model (GameViewModel.kt)**
- **Purpose**: Reactive state holder, lifecycle bridge between UI and engine
- **State Management** (Jetpack Compose Observable):
  - `currentScore`, `comboCount`, `wordsClearedCount`
  - `activePiece`, `nextPieceShapeType`, `heldPieceShapeType`
  - `questWord`, `secondaryQuestWord` (current riddles)
  - `stencilSlots` (live grid positions & match states)
  - `paceMode`, `isSingleTileMode`, `isPaperTheme`, `isRussian`
  - `celebrationTriggerTick` (one-time consumption for confetti)
  - Modal flags: `showRiddleSpotlight`, `showEncyclopediaModal`, `showDailyWordModal`
- **Responsibilities**:
  - Text-to-Speech (TTS) initialization & riddle playback
  - Database interaction (high scores, saved games, custom words)
  - Lifecycle-aware pause/resume (auto-pause on app background)
  - Undo history snapshots & restoration

#### 3. **Screen Hierarchy (Jetpack Compose)**

```
MainActivity
  └─ NavigationBridge (3 screens via rememberSaveable state)
      ├─ MenuScreen
      │   ├─ Game Mode Selection (Puzzle, Slow, Arcade, 1-Tile)
      │   ├─ Language Toggle (RU ↔ EN)
      │   ├─ Theme Toggle (Paper ↔ Dark)
      │   └─ Font Size & Accessibility
      ├─ GameScreen (Main gameplay)
      │   ├─ BoardView (Canvas-based grid rendering)
      │   ├─ RiddleHeaderCard (Current word + hint + TTS)
      │   ├─ NextPiecePreview & HeldPiecePreview
      │   ├─ Control Buttons (Move, Rotate, Hold, Hint, Magnet, Undo, Pause)
      │   ├─ Family Features Modals (Popovers)
      │   │   ├─ Riddle Spotlight
      │   │   ├─ Family Encyclopedia Album
      │   │   ├─ Custom Word Creator
      │   │   └─ Daily Word Challenge
      │   └─ Game Over & Score Save
      └─ LeaderboardScreen
          └─ High Score Table (by mode & pace)
```

#### 4. **Data Persistence (Room Database)**

```kotlin
// GameDatabase: Central DAO orchestrator
@Database(
    entities = [HighScoreEntity::class, SavedGameEntity::class, CustomFamilyWordEntity::class],
    version = 1
)
abstract class GameDatabase : RoomDatabase() {
    abstract fun gameDao(): GameDao
}

// Entities
- HighScoreEntity: (id, playerName, score, mode, paceMode, timestamp)
- SavedGameEntity: (id, boardState, activePiece, score, timestamp)
- CustomFamilyWordEntity: (id, word, riddle, createdBy, createdAt)
```

#### 5. **State Serialization**
- **GameStateSerializer**: Snapshots entire game state for Undo functionality
  - Captures: board grid, active piece, stencil slots, score, helper mechanics, held piece
  - Maintains up to 8 snapshots in a stack
  - Restores on demand without network calls

#### 6. **Dictionary & Word Selection**
- **Dictionary.kt**: Centralized word repository
  - `RU_WORDS`: 50+ Russian words organized by theme (HOME_COOKING, NATURE_ANIMALS, FAIRY_TALES_KIDS)
  - `EN_WORDS`: English translations & equivalents
  - `customFamilyWords`: User-created puzzles (persisted in Room DB)
  - Filtering: by theme, word length, language, daily challenge
- **WordDefinition**: Data class with word, riddle, category, fun fact, custom flag

---

## 📋 Contributing Guidelines

### Code Standards

#### Kotlin Style
- Follow [Kotlin Official Style Guide](https://kotlinlang.org/docs/coding-conventions.html)
- Use meaningful variable names (avoid single letters except loops)
- Prefer data classes for immutable state; mutable classes only where necessary
- Leverage Kotlin's null-safety (`?.`, `let`, `run`, `apply`)

**Example**:
```kotlin
// ✅ Good
val shouldClearLine = line.all { it.char != EMPTY_CHAR }
val nextPiece = Piece.generateRandom()

// ❌ Avoid
val x = line.filter { it.c != 'E' }.isEmpty()
val p = Piece()
```

#### Compose Best Practices
- Keep composables small and focused (single responsibility)
- Use `rememberSaveable` for state preservation across recompositions
- Avoid passing entire ViewModels; pass only needed state & callbacks
- Memoize expensive computations with `remember { }` or `derivedStateOf { }`

**Example**:
```kotlin
// ✅ Good
@Composable
fun BoardView(
    board: Array<Array<GameCell>>,
    onCellTapped: (Int, Int) -> Unit
) {
    Canvas(modifier = Modifier.fillMaxSize()) {
        // Render board
    }
}

// ❌ Avoid
@Composable
fun GameScreen(viewModel: GameViewModel) {
    // Don't pass entire viewModel to child composables
}
```

### Testing Requirements

Before submitting a PR:

1. **Unit Tests** (GameEngine logic)
   ```bash
   ./gradlew :app:testDebugUnitTest
   ```
   - Test tetromino rotations, collision detection, line clearing
   - Test stencil placement & completion logic
   - Test score calculations & combo mechanics

2. **Compose UI Tests** (Robolectric + Roborazzi snapshots)
   ```bash
   ./gradlew :app:testDebugUnitTest --tests "*ScreenTest"
   ```
   - Verify button interactions
   - Check text rendering (font sizes, language changes)
   - Visual regression tests via Roborazzi snapshots

3. **Manual Testing**
   - Play through all 4 pace modes (Puzzle, Slow, Arcade, 1-Tile)
   - Test on both Russian & English
   - Test accessibility (large font, TTS, voice input)
   - Verify undo history & state persistence

### Pull Request Process

1. **Create a feature branch** from `main`:
   ```bash
   git checkout -b feature/your-feature-name
   git checkout -b fix/bug-description
   ```

2. **Commit with clear messages**:
   ```bash
   git commit -m "feat: add daily word challenge"
   git commit -m "fix: resolve stencil placement on uneven terrain"
   git commit -m "refactor: extract BoardView into separate composable"
   ```

3. **Push to your fork**:
   ```bash
   git push origin feature/your-feature-name
   ```

4. **Submit PR with detailed description**:
   - What problem does it solve?
   - Which game modes / pace settings tested?
   - Any breaking changes?
   - Screenshots/videos of UI changes

5. **Address review feedback** and re-push (no force-push to avoid history loss)

### Common Development Tasks

#### Adding a New Word Theme
1. Add `WordTheme.YOUR_THEME` enum variant in `Dictionary.kt`
2. Add words to `RU_WORDS` list with matching `themeGroup`
3. Update MenuScreen theme filter dropdown
4. Add Compose UI test

#### Implementing a New Game Mode
1. Add `GameMode` enum variant in `GameViewModel.kt`
2. Extend `GameEngine.stepGameCycle()` with mode-specific logic
3. Add UI controls in `MenuScreen` and `GameScreen`
4. Add state serialization in `GameStateSerializer`
5. Write unit tests for new mechanics

#### Adding Voice Support for New Language
1. Update `Dictionary.kt` with translations
2. Modify `GameViewModel.speakRiddle()` language check:
   ```kotlin
   val locale = if (isRussian) Locale("ru", "RU") else Locale.ENGLISH
   tts?.setLanguage(locale)
   ```
3. Add Russian inflection to plurals in `russianLettersPlural()`
4. Test TTS on Android 11+ device (API 30+)

---

## ❓ FAQ & Troubleshooting

### Gameplay Questions

**Q: Can I pause the game mid-turn?**
A: Yes! Tap the **☕ Pause** button in the top bar. In Puzzle and 1-Tile modes, pieces wait indefinitely. The app auto-pauses if you switch to another app or receive a call.

**Q: What's the difference between Hint and Magnet?**
A: 
- **Hint (💡?)**: Costs 1 charge, reveals the hidden letter in one slot. Using a hint on a Magnet-assisted word counts as "hint used" for scoring.
- **Magnet (🧲)**: Free assistance that queues a helper piece with the correct letter. Doesn't consume hint charges; doesn't reset combos.

**Q: How often does the Daily Word reset?**
A: Once per calendar day (midnight in your device's timezone). The game tracks `lastDailyWordCompletedEpochDay` to prevent farming.

**Q: Can I undo more than 8 moves?**
A: No, the undo history keeps only the last 8 moves for performance. Plan ahead in Arcade mode!

**Q: What happens if the board fills to the top?**
A: 
- **Puzzle/Slow modes**: Warning banner appears. The game tries to help or relocate blocks. If unsuccessful, one row clears (preserving stencil & anchor letters).
- **Arcade mode**: Similar, but tougher—`Crossword Rescue` on first touch, `Game Over` on second.

### Technical Issues

**Q: App crashes on Android 11+ when TTS doesn't work**
A: Ensure TTS is installed on your device (usually pre-installed). Check device settings: *Settings → Accessibility → Text-to-Speech → Google Text-to-Speech Engine* (or similar). The app will display an honest error message if TTS unavailable.

**Q: Custom words aren't saved after app restart**
A: Verify Room Database is initialized:
```kotlin
val db = GameDatabase.getDatabase(context)
val repository = GameRepository(db)
```
Check logcat for SQLite errors. Clear app data (Settings → Apps → TetriCross → Storage → Clear Data) and restart.

**Q: Undo button greyed out even though I've made moves**
A: `canUndo` is only true if `moveHistory.isNotEmpty()`. Verify in `GameViewModel.undoLastMove()` that moves are being snapshot. Restart the game.

**Q: Paper theme not applying**
A: Ensure `isPaperTheme` is set in `GameViewModel` before composing. Check `Theme.kt` for `WarmPaperLightColorScheme`:
```kotlin
MyApplicationTheme(isPaperTheme = gameViewModel.isPaperTheme) {
    // All child composables inherit theme
}
```

**Q: Large font mode text overflows**
A: Check `isLargeFontMode` state. In `RiddleHeaderCard.kt`, ensure text uses `maxLines` and `overflow = TextOverflow.Ellipsis`:
```kotlin
Text(
    text = riddle,
    fontSize = if (isLargeFontMode) 18.sp else 14.sp,
    maxLines = 2,
    overflow = TextOverflow.Ellipsis
)
```

**Q: Score not saving after "Complete & Save"**
A: Verify repository transaction:
```kotlin
viewModelScope.launch {
    repository.insertHighScore(HighScoreEntity(...))  // Suspended coroutine
}
```
Check that the coroutine is not cancelled prematurely.

### Compilation & Build Issues

**Q: "Could not resolve all dependencies" error**
A: Run `./gradlew clean build` and check internet connection. Gradle downloads from Maven Central and Google repositories.

**Q: Compose compiler version mismatch**
A: Ensure `kotlin.compose` plugin version matches app's Kotlin version:
```gradle
alias(libs.plugins.kotlin.compose)  // Auto-managed via Version Catalog
```

**Q: APK too large**
A: Enable minification in `build.gradle.kts`:
```kotlin
buildTypes {
    release {
        isMinifyEnabled = true
        proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"))
    }
}
```

### Performance Optimization

**Q: Frame rate drops in Arcade mode**
A: 
- Reduce `boardStateTick` refresh frequency in `GameScreen.kt`
- Use Profiler (Android Studio → Profiler) to identify bottlenecks
- Avoid recomposing entire board on every frame; use `key()` wisely

**Q: TTS playback stutters**
A: 
- Ensure `TextToSpeech` is initialized on app launch, not mid-game
- Use `coroutineScope` to avoid blocking UI thread:
  ```kotlin
  viewModelScope.launch(Dispatchers.Default) {
      tts?.speak(text, TextToSpeech.QUEUE_ADD, null)
  }
  ```

---

## 📚 Roadmap

### Version 1.1 (Q1 2025)
- **Localization**: Full English UI + word pack (currently Russian-focused)
- **Cloud Sync**: Optional cloud backup of high scores & custom words
- **Social Leaderboard**: Share scores via QR code or link

### Version 1.2 (Q2 2025)
- **Advanced Themes**: Dark mode refinements, high-contrast mode for visually impaired
- **Sound Effects**: Optional audio for block placements, line clears, celebrations
- **Difficulty Presets**: Beginner (larger font, more hints), Standard, Hard (fewer hints)

### Version 2.0 (H2 2025)
- **Campaign Mode**: Episodic story with themed word packs
- **Multiplayer (Local)**: Pass-and-play with same device (Bluetooth future)
- **Custom Stencil Editor**: Design and share crossword patterns
- **AR Mode**: Visualize falling pieces in room with device camera

### Future Considerations
- Web version (via Kotlin Multiplatform Mobile)
- iPad/Tablet optimizations
- Accessibility: Voice input for move commands, haptic feedback patterns

---

## 🤝 Support & Community

### Getting Help

- **GitHub Issues**: Report bugs, request features → [svend4/game-one/issues](https://github.com/svend4/game-one/issues)
- **Discussion Forum**: Ask questions, share strategies → [GitHub Discussions](https://github.com/svend4/game-one/discussions) (coming soon)
- **Email Support**: Contact maintainers for accessibility concerns or family accounts → `support@example.com` (placeholder)

### Contributing to Documentation

Found a typo or unclear section in this README or inline code comments? Submit a quick PR:
```bash
git checkout -b docs/clarify-stencil-mechanics
# Edit README.md
git commit -m "docs: clarify stencil slot matching logic"
git push origin docs/clarify-stencil-mechanics
```

### Translations

Help translate TetriCross to more languages:
1. Fork the repo
2. Add `EN_WORDS` to `Dictionary.kt` (or other language)
3. Add translation of UI strings in `res/values-xx/strings.xml`
4. Submit PR with language tag (e.g., `feature/language-spanish`)

---

## 📜 License

TetriCross is released under the **GNU Affero General Public License v3 (AGPL v3)**.

**Key points:**
- ✅ Free to use, modify, and distribute
- ✅ You must provide source code if you distribute modified versions
- ✅ If TetriCross is used as a network service, users must be able to access your modified source
- 📄 Full license text: [LICENSE](./LICENSE)

**Commercial use**: For proprietary modifications, contact the maintainers to discuss licensing options.

---

## 🎓 Technical References & Dependencies

### Key Technologies

| Component | Technology | Version |
|-----------|-----------|---------|
| **UI Framework** | Jetpack Compose (Material 3) | Latest (BoM) |
| **Language** | Kotlin | 1.9.0+ |
| **Database** | Room ORM | Latest (BoM) |
| **State Management** | Jetpack Lifecycle + ViewModel | Latest |
| **Concurrency** | Kotlin Coroutines | Latest (BoM) |
| **Testing** | JUnit 4, Robolectric, Espresso | Latest |
| **UI Testing** | Roborazzi (screenshot testing) | Latest |
| **Text-to-Speech** | Android TTS Engine | API 21+ |
| **Build System** | Gradle 8.0+ | 8.0+ |

### Dependency Management

TetriCross uses Gradle's **Version Catalog** (`libs.versions.toml`) for centralized dependency versions:
```toml
[libraries]
androidx-compose-bom = { group = "androidx.compose", name = "compose-bom", version = "2024.10.00" }
androidx-compose-material3 = { group = "androidx.compose.material3", name = "material3" }
```

This ensures consistency across all modules and simplifies updates.

### Useful Libraries (Commented Out but Available)
- **Coil**: Image loading & caching
- **Retrofit + OkHttp**: Network requests (future cloud features)
- **Room (advanced)**: For more complex database schemas
- **DataStore**: Preferences storage (alternative to SharedPreferences)
- **Accompanist**: Supplementary Material Compose components

---

## 📖 Additional Resources

- [Jetpack Compose Documentation](https://developer.android.com/jetpack/compose)
- [Android Architecture Components](https://developer.android.com/topic/architecture)
- [Kotlin Coroutines Guide](https://kotlinlang.org/docs/coroutines-overview.html)
- [Room Database Documentation](https://developer.android.com/training/data-storage/room)
- [Material Design 3 Guidelines](https://m3.material.io/)
- [Kotlin Multiplatform Mobile (Future Consideration)](https://www.jetbrains.com/help/kotlin-multiplatform-mobile/)

---

## 🙏 Acknowledgments

TetriCross was created as a family-first game to bring joy to players of all ages—from curious children learning new words to seniors enjoying cognitive entertainment. Special thanks to everyone who tests, translates, reports bugs, and contributes ideas to make this game accessible and fun for all.

---

**Happy puzzling! 🧩🎮📖**

*Last Updated: December 2024 | TetriCross v1.0*
