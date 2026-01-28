# Basketball Shot Video Labeler - Design Document

## Executive Summary
A minimal, dependency-free video labeling tool for marking key frames in basketball shooting form videos. Outputs JSON files for testing a MediaPipe-based real-time shooting analysis algorithm.

## Problem Statement
Testing a real-time basketball shooting form analysis algorithm requires ground truth data. Pre-recorded videos of players shooting need to be manually labeled with specific keyframe positions so the MediaPipe state machine detection can be validated against known-correct frame markers.

## Target Users
Developer(s) testing the shooting form analysis algorithm. Needs to be functional, not pretty - prioritizing simplicity and minimal dependencies over polish.

---

## Architecture & Technical Decisions

### Implementation Approach
**Single HTML file** with embedded JavaScript and CSS.

**Rationale:**
- Zero dependencies - no npm, no Python packages, no build step
- Just open the file in a browser to run
- Portable - can copy to any machine with a browser
- Approximately 400-600 lines of code total

### Technology Stack
| Component | Choice | Notes |
|-----------|--------|-------|
| Runtime | Modern browser | Chrome, Firefox, Safari, Edge |
| Video playback | HTML5 `<video>` element | Native browser support for MP4 |
| Frame navigation | `video.currentTime` manipulation | Step by `1/fps` seconds |
| UI framework | None | Vanilla JavaScript + DOM |
| Styling | Minimal inline CSS | Functional, not pretty |
| File I/O | File API + download links | `<input type="file">`, `<a download>` |
| State management | Plain JavaScript object | In-memory, saved to JSON files |

### Key Technical Details

#### Frame-by-Frame Navigation
HTML5 video doesn't provide true frame access. Workaround:
```javascript
const fps = 30; // or detect from metadata
const frameTime = 1 / fps;
video.currentTime += frameTime; // next frame
video.currentTime -= frameTime; // prev frame
currentFrame = Math.floor(video.currentTime * fps);
```

#### File Handling
- **Load video**: `<input type="file" accept=".mp4">` → `URL.createObjectURL(file)`
- **Save JSON**: Create Blob → `<a href="blob:..." download="name.json">`
- **Load JSON**: `<input type="file" accept=".json">` → `FileReader` → `JSON.parse()`

#### Data Structure (in-memory)
```javascript
const state = {
  videoFile: "player1_shots.mp4",
  fps: 30,
  currentShot: 0,
  shots: [
    {
      shot_number: 1,
      keypoints: {
        legs_start_bending: 45,      // frame number or null
        leg_bend_low_point: 52,
        ball_low_point: null,        // not yet labeled
        // ... etc
      }
    }
  ]
};
```

---

## Features

### Feature 1: Video Loading
**Priority**: High
**Dependencies**: None

#### User Story
As a developer, I want to open an MP4 video file so that I can label its frames.

#### User Flow
1. Click "Open Video" button or drag-and-drop file
2. File picker opens (filtered to .mp4)
3. Video loads and displays first frame
4. Video filename is captured for JSON output

#### Acceptance Criteria
- [ ] Can select MP4 file from local filesystem
- [ ] Video displays in player area
- [ ] Filename is stored for export

#### Edge Cases
- Invalid file type: Show error message, don't crash
- Large file: Browser handles natively, may take time to load

---

### Feature 2: Video Playback & Navigation
**Priority**: High
**Dependencies**: Feature 1

#### User Story
As a developer, I want to play, pause, and step through video frames so that I can find the exact frames to label.

#### User Flow
1. Press play/pause button or spacebar to toggle playback
2. When paused, use left/right arrow keys to step frame-by-frame
3. Click on timeline scrubber to jump to approximate position
4. Current frame number displayed prominently

#### Acceptance Criteria
- [ ] Play/pause toggle with spacebar
- [ ] Frame-by-frame forward/backward when paused (arrow keys)
- [ ] Timeline scrubber for coarse navigation
- [ ] Current frame number always visible
- [ ] Current timestamp always visible

#### Edge Cases
- At first frame, back button does nothing
- At last frame, forward button does nothing

---

### Feature 3: Frame Labeling
**Priority**: High
**Dependencies**: Feature 2

#### User Story
As a developer, I want to mark the current frame with a specific keypoint label so that I can build ground truth data.

#### User Flow
1. Navigate to desired frame
2. Click keypoint button or press corresponding hotkey (1-9, 0, -)
3. Frame number is recorded for that keypoint in current shot
4. Visual feedback shows label was applied
5. Can overwrite by labeling same keypoint again

#### Acceptance Criteria
- [ ] 11 keypoint buttons displayed with labels
- [ ] Keyboard shortcuts for quick labeling
- [ ] Visual confirmation when label applied
- [ ] Can update/overwrite existing label
- [ ] Labels show their current frame number (if set)

#### Keypoints (with hotkeys)
| # | Hotkey | ID | Display Name |
|---|--------|-----|--------------|
| 1 | 1 | legs_start_bending | Legs start bending (shot start) |
| 2 | 2 | leg_bend_low_point | Low point of leg bend |
| 3 | 3 | ball_low_point | Low point of ball |
| 4 | 4 | ball_starts_upward | Ball starts moving upward |
| 5 | 5 | legs_start_extending | Legs start extending |
| 6 | 6 | arms_most_acute | Arms most acute angle |
| 7 | 7 | set_point | Set point |
| 8 | 8 | legs_fully_extended | Legs fully extended |
| 9 | 9 | arms_fully_extended | Shooting arms fully extended |
| 10 | 0 | feet_leave_ground | Feet leave ground |
| 11 | - | feet_land | Feet land |

#### Edge Cases
- Labeling without video loaded: Buttons disabled
- Pressing hotkey without video: Ignored

---

### Feature 4: Multi-Shot Management
**Priority**: High
**Dependencies**: Feature 3

#### User Story
As a developer, I want to label multiple shots within a single video so that I can efficiently process videos with multiple shooting sequences.

#### User Flow
1. Label all keypoints for shot 1
2. Click "New Shot" or press `N`
3. Shot counter increments, keypoint labels reset for new shot
4. Previous shots remain saved
5. Can switch between shots to review/edit

#### Acceptance Criteria
- [ ] "New Shot" button to start fresh shot
- [ ] Shot selector/list to switch between shots
- [ ] Current shot number displayed
- [ ] Each shot has independent keypoint labels
- [ ] Can delete a shot

#### Edge Cases
- Creating new shot with current shot empty: Warn or allow (user may want to skip)
- Deleting only shot: Reset to empty shot 1

---

### Feature 5: Save/Load Progress
**Priority**: Medium
**Dependencies**: Feature 4

#### User Story
As a developer, I want to save my labeling progress and resume later so that I don't have to complete a video in one session.

#### User Flow
1. Click "Save Progress" or press `Ctrl+S`
2. JSON file downloads with current state
3. Later, open the app, load video, click "Load Progress"
4. Select previously saved JSON file
5. All shots and labels restored

#### Acceptance Criteria
- [ ] Save current state to JSON file (downloads)
- [ ] Load state from JSON file
- [ ] State includes: video filename, all shots with all keypoints
- [ ] Warning if loading progress for different video

---

### Feature 6: Export Final JSON
**Priority**: High
**Dependencies**: Feature 4

#### User Story
As a developer, I want to export the final labeled data as JSON so that I can use it to test my MediaPipe algorithm.

#### User Flow
1. Finish labeling all shots
2. Click "Export JSON"
3. JSON file downloads with standardized format
4. File can be used directly by test suite

#### Acceptance Criteria
- [ ] Export button generates JSON
- [ ] JSON includes video filename
- [ ] JSON includes array of shots with frame numbers
- [ ] Filename defaults to `{video_name}_labels.json`

#### Output Format
```json
{
  "video": "player1_shots.mp4",
  "fps": 30,
  "shots": [
    {
      "shot_number": 1,
      "keypoints": {
        "legs_start_bending": 45,
        "leg_bend_low_point": 52,
        "ball_low_point": 58,
        "ball_starts_upward": 61,
        "legs_start_extending": 60,
        "arms_most_acute": 63,
        "set_point": 65,
        "legs_fully_extended": 72,
        "arms_fully_extended": 78,
        "feet_leave_ground": 70,
        "feet_land": 95
      }
    }
  ]
}
```

---

## UI Layout

```
+--------------------------------------------------+
|  [Open Video]  [Save Progress]  [Load Progress]  |
+--------------------------------------------------+
|                                                  |
|              VIDEO PLAYER AREA                   |
|                                                  |
+--------------------------------------------------+
|  [<<] [<] [ ▶/❚❚ ] [>] [>>]   Frame: 127 / 450  |
|  ============|=========================  0:04.23 |
+--------------------------------------------------+
|  Shot: [1] [2] [3]  [+ New Shot] [Delete Shot]   |
+--------------------------------------------------+
|  KEYPOINTS (click or use hotkey)                 |
|  [1: Legs bend: F45] [2: Leg low: F52] ...       |
+--------------------------------------------------+
|  [Export JSON]                                   |
+--------------------------------------------------+
```

---

## Dependency Graph

```
Feature 1: Video Loading (standalone)
    ↓
Feature 2: Playback & Navigation (depends on 1)
    ↓
Feature 3: Frame Labeling (depends on 2)
    ↓
Feature 4: Multi-Shot Management (depends on 3)
   ↓ ↓
Feature 5: Save/Load     Feature 6: Export JSON
(depends on 4)           (depends on 4)
```

### Implementation Order
1. **Video Loading + Playback** - Core foundation
2. **Frame Labeling** - Main purpose of the tool
3. **Multi-Shot Management** - Required for real use
4. **Export JSON** - Needed to use the data
5. **Save/Load Progress** - Convenience feature, can work without

---

## File Structure

```
video-tagger/
├── index.html          # The entire application (single file)
├── design.md           # This document
└── README.md           # Brief usage instructions (optional)
```

---

## Notes & Assumptions
- Videos are assumed to be 30fps unless metadata indicates otherwise
- Frame numbers are 0-indexed (first frame = 0)
- Not all keypoints need to be labeled for a shot to be valid
- Tool is for local development use only
- Tested primarily in Chrome (other browsers should work)
