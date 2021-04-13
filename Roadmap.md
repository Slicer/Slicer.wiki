# 3D Slicer roadmap

This is a work in progress. Somewhat inspired by how vscode teams manages its [roadmap](https://github.com/microsoft/vscode-wiki/blob/main/Roadmap.md).

- Improve usability
  - [ ] Make simple things simple and complex things possible.
  - [ ] Implement internationalization infrastructure, provide localization in English, French, and Spanish
  - [ ] Add global undo/redo
  - [ ] Clean up scene view (make it only store display properties; use sequence nodes for storing old states of nodes)
  - [ ] Move documentation from wiki to readthedocs
- Improve visual appearance
  - [ ] Utilize VTK's new rendering features (PBR)
  - [ ] Improve markups appearance (anti-aliasing, movable labels, ...)
  - [ ] :runner: Improve dark mode
  - [ ] Improve icons (make their style more consistent, higher resolution)
- Improve extensions infrastructure
  - [ ] :runner: Upgrade extensions server with more modern and faster backend
- Reduce and simplify Slicer core source code.
  - Remove rarely used or obsolete features.
    - [ ] Deprecate Annotations module (replaced by Markups, Screen Capture, Scene views)
    - [ ] Remove Editor module (replaced by Segment Editor)
    - [ ] Remove lightbox view mode (very limited compared to multiple views; replaced by lightbox mode in Screen Capture module)
  - Move non-essential features to extensions.
  - [ ] Use VTK oriented image data everywhere
- Be more friendly to Python users
  - Make it possible to use Slicer features from any Python environment

-Test 
