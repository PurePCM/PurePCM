name: Bug Report
description: Report an issue with the PurePCM app or addon playback
title: "[Bug]: "
labels: ["bug"]
body:
  - type: textarea
    id: description
    attributes:
      label: What happened?
      description: A clear and concise description of the bug.
    validations:
      required: true
  - type: textarea
    id: steps
    attributes:
      label: Steps to reproduce
      placeholder: |
        1. Open PurePCM
        2. Go to ...
        3. Play track ...
    validations:
      required: true
  - type: input
    id: app_version
    attributes:
      label: PurePCM Version
      placeholder: e.g. 1.0.0
    validations:
      required: true
  - type: input
    id: android_version
    attributes:
      label: Android Version & Device
      placeholder: e.g. Android 15, Pixel 8
    validations:
      required: true
  - type: input
    id: addon
    attributes:
      label: Addon / Plugin (optional)
      description: Name of the addon involved, if any. Do NOT paste private tokens or secret URLs.
