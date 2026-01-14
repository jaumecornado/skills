---
name: swiftui-tvos-media-app
description: Build or improve tvOS SwiftUI media catalog apps with standard tvOS content lockups, shelves, focus/hover behavior, hero headers, fold snapping, product pages, search, and sidebar tab views. Use when asked to create or enhance tvOS app UI, implement the Apple tvOS media catalog tutorial patterns, or adapt media-catalog UX in SwiftUI.
---

# SwiftUI tvOS Media App

## Overview

Implement a tvOS media catalog UI in SwiftUI using Apple-recommended patterns for lockups, shelves, focus, and navigation.
Ground decisions in the Apple tutorial and sample code summarized in the references file.

## Quick start

1. Identify the tvOS target version, current app structure, and required screens (landing shelves, product page, search, sidebar).
2. Choose lockup styles and shelf layout, then implement focus/hover behavior to validate navigation early.
3. Add above/below-the-fold header behavior and optional fold snapping.
4. Build product pages with material gradient, action stacks, and expandable descriptions.
5. Implement search with a grid, stable sorting, and suggestions.
6. Validate focus paths and remote navigation across sections.

## Implementation guidance

- Load `references/tvos-media-catalog-guide.md` for patterns, code snippets, and do/dont notes derived from the Apple tutorial.
- Reuse the lockup, shelf, focus, hero header, product page, and search patterns in that reference before inventing new layouts.
- Keep changes consistent with the existing architecture; prefer small, focused view components and reuse them.

## Output expectations

- Provide SwiftUI code snippets that fit the existing project and call out tvOS-specific APIs.
- Ask for only the minimal missing inputs (assets, data models, or tvOS target details).
