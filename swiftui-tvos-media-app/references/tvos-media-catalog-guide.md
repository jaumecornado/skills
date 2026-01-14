# tvOS Media Catalog in SwiftUI (Reference)

## Table of contents
- Sources
- Sample views in the Apple project
- Lockups (content tiles)
- Information-dense lockups
- Shelves (rows of content)
- Above and below the fold
- Fold snapping
- Product highlight pages
- Search
- Sidebar tab view (tvOS 18)

## Sources
- Apple Developer tutorial: https://developer.apple.com/documentation/SwiftUI/Creating-a-tvOS-media-catalog-app-in-SwiftUI
- WWDC24 10207: https://developer.apple.com/wwdc24/10207/

## Sample views in the Apple project
- StackView: landing page with hero header and shelves, above/below fold behavior
- ButtonsView: tvOS button styles
- DescriptionView: product detail page with material blur
- SearchView: search UI with searchable and suggestions
- SidebarContentView: sidebar tab view style (tvOS 18)
- HeroHeaderView: material gradient header

## Lockups (content tiles)
- Use `.buttonStyle(.borderless)` for standard lockups and focus effects.
- Put `Image` and `Text` as separate views inside the button label (avoid `Label` when you need a vertical stack).
- The first `Image` inside the label gets the default hover effect; attach `.hoverEffect(.highlight)` to the exact view you want.

Example:
```swift
Button { /* action */ } label: {
    Image("discovery_portrait")
        .resizable()
        .frame(width: 250, height: 375)
    Text("Borderless Portrait")
}
```

### Hover effect targeting
```swift
Button { /* action */ } label: {
    Image(systemName: "person.circle")
        .font(.title)
        .background(Color.blue.grayscale(0.7))
        .hoverEffect(.highlight)
    Text("Shaped")
}
.buttonBorderShape(.circle)
```

## Information-dense lockups
- Use `.buttonStyle(.card)` for a platter and more subtle motion.
- Use padding inside the label to resemble Apple TV search results.
- Optional: create a custom `LabelStyle` to keep call sites clean.

Example card label style:
```swift
struct CardOverlayLabelStyle: LabelStyle {
    func makeBody(configuration: Configuration) -> some View {
        ZStack(alignment: .bottomLeading) {
            configuration.icon
                .resizable()
                .aspectRatio(400 / 240, contentMode: .fit)
                .overlay {
                    LinearGradient(
                        stops: [
                            .init(color: .black.opacity(0.6), location: 0.1),
                            .init(color: .black.opacity(0.2), location: 0.25),
                            .init(color: .black.opacity(0), location: 0.4)
                        ],
                        startPoint: .bottom, endPoint: .top
                    )
                }
                .overlay {
                    RoundedRectangle(cornerRadius: 12)
                        .stroke(lineWidth: 2)
                        .foregroundStyle(.quaternary)
                }

            configuration.title
                .font(.caption.bold())
                .foregroundStyle(.secondary)
                .padding(6)
        }
        .frame(maxWidth: 400)
    }
}
```

## Shelves (rows of content)
- Use horizontal `ScrollView` + `LazyHStack`.
- Call `.scrollClipDisabled()` so focused tiles can scale and lift.
- Apply `.buttonStyle(...)` on the shelf container.
- Use `.containerRelativeFrame` to align lockups with safe area and spacing.

Example:
```swift
ScrollView(.horizontal) {
    LazyHStack(spacing: 40) {
        ForEach(assets) { asset in
            Button { /* action */ } label: {
                asset.portraitImage
                    .resizable()
                    .aspectRatio(250 / 375, contentMode: .fit)
                    .containerRelativeFrame(.horizontal, count: 6, spacing: 40)
                Text(asset.title)
            }
        }
    }
}
.scrollClipDisabled()
.buttonStyle(.borderless)
```

## Above and below the fold
- Combine `ScrollTargetBehavior` with a gradient material background.
- Use `.focusSection()` on the header so focus can move up reliably.
- Track fold state using `.onScrollVisibilityChange`.

Header section example:
```swift
VStack(alignment: .leading) {
    // Header content.
}
.frame(maxWidth: .infinity, alignment: .leading)
.focusSection()
.containerRelativeFrame(.vertical, alignment: .topLeading) { length, _ in
    length * 0.8
}
.onScrollVisibilityChange { visible in
    withAnimation {
        belowFold = !visible
    }
}
```

Material gradient background:
```swift
Image("beach_landscape")
    .resizable()
    .aspectRatio(contentMode: .fill)
    .overlay {
        Rectangle()
            .fill(.regularMaterial)
            .mask {
                LinearGradient(
                    stops: [
                        .init(color: .black, location: 0.25),
                        .init(color: .black.opacity(belowFold ? 1 : 0.3), location: 0.375),
                        .init(color: .black.opacity(belowFold ? 1 : 0), location: 0.5)
                    ],
                    startPoint: .bottom, endPoint: .top
                )
            }
    }
    .ignoresSafeArea()
```

## Fold snapping
- Use a custom `ScrollTargetBehavior` to snap to the header or first shelf.

```swift
ScrollView {
    // content
}
.scrollTargetBehavior(
    FoldSnappingScrollTargetBehavior(
        aboveFold: !belowFold,
        showcaseHeight: showcaseHeight
    )
)

struct FoldSnappingScrollTargetBehavior: ScrollTargetBehavior {
    var aboveFold: Bool
    var showcaseHeight: CGFloat

    func updateTarget(_ target: inout ScrollTarget, context: TargetContext) {
        if aboveFold && target.rect.minY < showcaseHeight * 0.3 {
            return
        }
        if !aboveFold && target.rect.minY > showcaseHeight {
            return
        }

        let revealThreshold = showcaseHeight * 0.7
        let snapRange = revealThreshold...showcaseHeight

        if aboveFold || snapRange.contains(target.rect.origin.y) {
            target.rect.origin.y = showcaseHeight
        } else {
            target.rect.origin.y = 0
        }
    }
}
```

## Product highlight pages
- Use a material gradient with the product artwork as a blurred background when scrolling below the fold.
- Stretch bordered button backgrounds by applying `.frame(maxWidth: .infinity)` to the label content.
- Use a `.plain` button to show a truncated description, then present full text with `fullScreenCover`.

Button stack example:
```swift
VStack(spacing: 12) {
    Button { /* action */ } label: {
        Text("Sign Up")
            .font(.body.bold())
            .frame(maxWidth: .infinity)
    }

    Button { /* action */ } label: {
        Text("Buy or Rent")
            .font(.body.bold())
            .frame(maxWidth: .infinity)
    }

    Button { /* action */ } label: {
        Label("Add to Up Next", systemImage: "plus")
            .font(.body.bold())
            .frame(maxWidth: .infinity)
    }
}
```

Full description overlay:
```swift
.fullScreenCover(isPresented: $showDescription) {
    VStack(alignment: .center) {
        Text(loremIpsum)
            .frame(maxWidth: 600)
    }
}
```

## Search
- Use `LazyVGrid` with landscape lockups to show more results per screen.
- Apply `.searchable` and `.searchSuggestions` modifiers.
- Keep grid content stable by sorting results.

Example:
```swift
ScrollView(.vertical) {
    LazyVGrid(
        columns: Array(repeating: .init(.flexible(), spacing: 40), count: 4),
        spacing: 40
    ) {
        ForEach(results) { asset in
            Button { /* action */ } label: {
                asset.landscapeImage
                    .resizable()
                    .aspectRatio(16 / 9, contentMode: .fit)
                Text(asset.title)
            }
        }
    }
    .buttonStyle(.borderless)
}
.scrollClipDisabled()
.searchable(text: $searchTerm)
.searchSuggestions {
    ForEach(suggestions, id: \.self) { suggestion in
        Text(suggestion)
    }
}
```

## Sidebar tab view (tvOS 18)
- Use the new tvOS 18 sidebar-adaptive tab view style for sectioned navigation.
- Confirm the exact API name in the current SDK if the project target differs.
