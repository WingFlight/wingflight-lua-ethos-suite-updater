## 0.0.27

- Build the macOS Apple Silicon updater on GitHub's macos-15 runner, as macos-14 is retired.
- Describe the updater as cross-platform in the README.

## 0.0.26

- Version bump for release alignment; no updater-relevant changes this cycle.

## 0.0.25

- Version bump for release alignment; no updater-relevant changes this cycle.

## 0.0.24

- Version bump for release alignment; no updater-relevant changes this cycle.

## 0.0.23

- Version bump for release alignment; no updater-relevant changes this cycle.

## 0.0.22

- Wait up to 60 s for the radio drive to mount after switching it to storage mode, instead of about 12 s, so a slow USB mount no longer fails with "Radio drive not found".
- Only accept a scripts folder on a fixed disk when the drive carries an Ethos marker, so a folder such as C:\scripts is no longer mistaken for the radio.
- Always bundle HID support into the updater builds.

## 0.0.21

- Version bump for release alignment; no updater-relevant changes this cycle.

## 0.0.20

- Version bump for release alignment; no updater-relevant changes this cycle.

## 0.0.19

- Version bump for release alignment; no updater-relevant changes this cycle.

## 0.0.18

- Version bump for release alignment; no updater-relevant changes this cycle.

## 0.0.17

- Version bump for release alignment; no updater-relevant changes this cycle.

## 0.0.16

- Version bump for release alignment; no updater-relevant changes this cycle.

## 0.0.15

- Clean up unintended line-ending churn accidentally introduced in a previous version bump.

## 0.0.14

- Version bump for release alignment; no updater-relevant changes this cycle.

## 0.0.13

- Version bump for release alignment; no updater-relevant changes this cycle.

## 0.0.12

- Version bump for release alignment; no updater-relevant changes this cycle.

## 0.0.11

- Refresh updater logos and bundled README artwork.

## 0.0.6

- Version bump for release alignment; no updater-relevant changes this cycle.

## 0.0.5

- Development channel can now install directly from any repository branch, not just master
- Development channel now lists open pull requests (including forks) as installable options
- Version list no longer fails to load entirely if a single GitHub API call (releases, branches, or pull requests) times out

## 0.0.4

- Version bump for release alignment; no updater-relevant changes this cycle.

## 0.0.3

- Version bump for release alignment; no updater-relevant changes this cycle.

## 0.0.2

- Align updater packaging and naming with Wingflight
- Handle updater executable naming for Wingflight releases

## 0.0.1

- First release of the Wingflight Ethos Suite updater, starting a fresh release history independent of Rotorflight
