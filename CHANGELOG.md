# Changelog

All notable changes to Translation Studio will be documented here.

## [0.4.0] - 2025-01-21

### Added
- **Standalone Windows Package** - No Python installation required
- **Bundled COMET Model** - Works completely offline, no downloads needed
- **Auto-start COMET Service** - Evaluation service starts automatically with the app

### Changed
- Significantly improved Windows compatibility
- Optimized package size with CPU-only PyTorch

### Technical
- COMET service bundled as Tauri sidecar
- Model embedded in executable (~1.5GB)
- Installer size reduced through NSIS compression

## [0.3.0] - 2025-01-20

### Added
- Windows build support via GitHub Actions
- Cross-platform release workflow

### Fixed
- Notification positioning on Windows (no longer hidden by navbar)
- Tauri version compatibility issues

## [0.2.0] - 2025-12-26

### Added
- Assignments system for teachers and students
- Dashboard card animations
- COMET score glow effect

### Changed
- UI/UX polish throughout the app
- Improved sidebar profile loading

### Fixed
- i18n fixes for Evaluation tab
- Various Vue component warnings

## [0.1.0] - Initial Release

### Features
- Translation workspace with source/reference/translation panels
- COMET evaluation integration
- LLM enhancement with multiple providers
- Chat interface for AI assistance
- Knowledge base management
- Beautiful glass morphism UI
- Dark/Light theme support
- Bilingual (Chinese/English) interface
