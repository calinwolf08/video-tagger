# Basketball Shot Video Labeler - Implementation Plan

## Overview

This implementation plan breaks down a single-file HTML/JS/CSS video labeling application into implementable tasks. Since this is a single HTML file with no external dependencies (~400-600 LOC total), the features are tightly coupled but can still be implemented incrementally with testable checkpoints.

**Key Constraints:**
- Single HTML file with embedded JS and CSS
- Zero external dependencies
- ~400-600 lines total
- Features must be implemented sequentially due to dependencies

## Feature Breakdown

### Feature 1.0: Video Loading
**Parallel Group**: 1
**Estimated Tasks**: 2

#### Rationale
This is the foundation - without video loading, nothing else works. We start with the basic HTML structure and file input handling.

#### Tasks
1. **Task 1.1: HTML Structure & Styling** - Create the base HTML document with layout structure and CSS styles
2. **Task 1.2: Video File Loading** - Implement file input, drag-drop, and video element initialization

---

### Feature 2.0: Video Playback & Navigation
**Parallel Group**: 1
**Estimated Tasks**: 2

#### Rationale
Depends directly on Feature 1. Frame-by-frame navigation is critical for labeling accuracy. This feature establishes the core interaction pattern.

#### Tasks
1. **Task 2.1: Playback Controls** - Play/pause toggle, spacebar shortcut, timeline scrubber
2. **Task 2.2: Frame Navigation** - Frame-by-frame stepping with arrow keys, frame/time display

---

### Feature 3.0: Frame Labeling
**Parallel Group**: 1
**Estimated Tasks**: 2

#### Rationale
Core functionality of the tool. Depends on Feature 2 for frame navigation. Introduces the keypoint data model.

#### Tasks
1. **Task 3.1: State Management & Data Model** - Implement in-memory state structure for shots and keypoints
2. **Task 3.2: Keypoint Labeling UI** - Buttons, hotkeys, visual feedback for labeling frames

---

### Feature 4.0: Multi-Shot Management
**Parallel Group**: 1
**Estimated Tasks**: 1

#### Rationale
Extends the labeling system to support multiple shots per video. Required for real-world use where videos contain multiple shooting sequences.

#### Tasks
1. **Task 4.1: Shot Management** - New shot creation, shot switching, shot deletion, shot list display

---

### Feature 5.0: Export JSON
**Parallel Group**: 1
**Estimated Tasks**: 1

#### Rationale
Essential for using the labeled data with the MediaPipe algorithm. This is the primary output of the tool.

#### Tasks
1. **Task 5.1: JSON Export** - Generate and download JSON file with standardized format

---

### Feature 6.0: Save/Load Progress
**Parallel Group**: 1
**Estimated Tasks**: 1

#### Rationale
Convenience feature allowing work to be saved and resumed. Lower priority than export but important for usability with long videos.

#### Tasks
1. **Task 6.1: Progress Persistence** - Save state to JSON, load state from JSON, video mismatch warning

---

## Parallel Groups Explained

| Group | Features | Reason |
|-------|----------|--------|
| 1 | All Features (1-6) | Single-file app with sequential dependencies; each feature builds on the previous |

**Note:** Due to the single-file architecture and strict dependency chain, all features must be in the same parallel group. They will be implemented sequentially.

## Implementation Order

Strict order (respecting dependencies):
1. **Feature 1.0: Video Loading** - Foundation
2. **Feature 2.0: Playback & Navigation** - Requires video element
3. **Feature 3.0: Frame Labeling** - Requires frame navigation
4. **Feature 4.0: Multi-Shot Management** - Extends labeling
5. **Feature 5.0: Export JSON** - Requires shot data
6. **Feature 6.0: Save/Load Progress** - Requires shot data

## Shared Files to Watch

- `index.html` - The ONLY file; all features modify this single file

## Testing Strategy

Since this is a single HTML file with no build system:
- **Manual testing**: Open in browser, verify functionality at each task
- **Incremental verification**: Each task should result in a working (partial) application
- **Test data**: Create sample MP4 files for testing playback and labeling

## Task Completion Criteria

Each task is complete when:
1. The specified functionality works in a browser
2. No JavaScript console errors
3. UI is functional (doesn't need to be polished)
4. Previous functionality still works (no regressions)
