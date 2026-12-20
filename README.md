[![CI][status]][ci]
[![COV][cov]][ci]
[![][spiv]][spi]
[![][spip]][spi]
[![License: MIT][mit]][license]

# brh-splitview

This is a custom SwiftUI view that manages the layout of two child views ("panes") by the position of a third "divider" view.
Uses the [Composable Architecture][tca] (TCA) by [Point-Free][pf] for handling state.

The three views are provided to a [SplitView][sv] instance via SwiftUI @ViewBuilder arguments:

```
public var body: some View {
  SplitView(store: store) {
    Text("Hello")
  } divider: {
    HandleDivider()
  } secondary: {
    Text("World")
  }.splitViewConfiguration(.init())
}
```

Included in this repo is a [demo app][demo] that runs on macOS and iOS. The app contains a vertical split view with the lower
child pane holding a horizontal split view. The split view configurations enable dragging to close a child pane -- the
horizontal split view allows it for both child panes, while the vertical orientation only allows it for the lower child pane.
Inside each child view is a button that controls visibility of its sibling. Below is an animated image of the macOS version:

![](media/macOS.gif?raw=true)

And below shows the app running on an iOS device:

<img src="media/iOS.gif?raw=true" width="300">

# Features

* Divider and child views are any SwiftUI `@ViewBuilder` values you provide to the `SplitView` view constructor.
* Inject custom configurations through the `.splitViewConfiguration` View modifier.
* Dividers can close either or both child views if you drag the divider over a certain amount of the child view pane.
* Blurs the child view pane that will be closed.
* Double-clicking on a divider can close a view as well.
* State of child pane visibility is available for tracking and manipulation in the SplitView's TCA store.
* VoiceOver support for divider movement and closing of a chile pane if allowed.

> NOTE: when a child pane is closed, the divider disappears as well and is not seen by VoiceOver. You should provide a button
> to reveal the closed child.

# Configuration

The [SplitViewConfiguration][svc] struct controls the layout and behavior of the views. It currently has the following
attributes:

* orientation -- the layout of the child views (`.horizontal` or `.vertical`)
* draggableRange (ClosedRange) -- the range that the divider can be moved over. If `dragToHidePanes` (below) is empty then
  dragging is limited to this. Otherwise, dragging outside of this range will result in closing a child pane.
* dragToHidePanes ([SplitViewPanes][svp]) -- which child panes can be closed by dragging into their minimum area. By default
  none are. Affects the behavior of the `draggableRange` above.
* doubleClickToClose ([SplitViewPanes][svp]) -- which child pane to close when the divider is double-tapped/clicked. By
  default none are.
* visibleDividerSpan (Double) -- the width or height of the divider. Dividers can draw outside of this span, including
  defining a bigger area for touch tracking.

Since v1.1, `draggableRange` now takes a `DraggableRangeType` which has two cases: `.normalized` for the existing way of
specifying a drag bounds, and a `.fixedLength` case that holds two span values (eg. `.fixedLength(100, 100)`) that provides a
boundary limit in pixels. These values will be converted into normalized values during drag operations by dividing them by the
view's span value. This allows for better drag behavior under multiple device sizes when the limits an better be expressed in
terms of pixels rather than as a percentage of a view's dimension.

# Divider Examples

The source currently contains three divider views:

* [Debug][debug] -- used during development with separate overlapping regions for the divider and the hit tracking area.
* [Minimal][minimal] -- just draws a solid line. The line width and the color are configurable.
* [Handle][handle] -- draws a solid line as well as a handle that serves as a visual hint that the divider can be dragged by
  the user.

# Alternatives

In [another project][sfp] I was originally using [SplitView][shsv] by [Steve Harris][sh] which is very nice, but after having
some difficulty integrating it into my app that is based on TCA, I opted to write my own. My version adopts many of the same
features, but it does have a hard dependency on TCA, so consider Steve's implementation if you are looking for a SwifUI-only
version.


[ci]: https://github.com/bradhowes/brh-splitview/actions/workflows/CI.yml
[status]: https://github.com/bradhowes/brh-splitview/actions/workflows/CI.yml/badge.svg
[cov]: https://img.shields.io/endpoint?url=https%3A%2F%2Fgist.githubusercontent.com%2Fbradhowes%2F16c85b76b7ca6fa55902ac6661e3bfde%2Fraw%2Fbrh-splitview-coverage.json
[spi]: https://swiftpackageindex.com/bradhowes/brh-splitview
[spiv]: https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2Fbradhowes%2Fbrh-splitview%2Fbadge%3Ftype%3Dswift-versions
[spip]: https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2Fbradhowes%2Fbrh-splitview%2Fbadge%3Ftype%3Dplatforms
[mit]: https://img.shields.io/badge/License-MIT-A31F34.svg
[license]: https://opensource.org/licenses/MIT
[tca]: https://github.com/pointfreeco/swift-composable-architecture
[pf]: https://www.pointfree.co

[sv]: Sources/brh-splitview/SplitViewFeature.swift
[demo]: BRHSplitViewDemo
[svc]: Sources/brh-splitview/SplitViewConfiguration.swift
[svp]: Sources/brh-splitview/SplitViewPanes.swift
[debug]: Sources/brh-splitview/Dividers/Debug.swift
[minimal]: Sources/brh-splitview/Dividers/Minimal.swift
[handle]: Sources/brh-splitview/Dividers/Handle.swift
[sfp]: https://github.com/bradhowes/SoundFontsPlus
[shsv]: https://github.com/stevengharris/SplitView
[sh]: https://github.com/stevengharris
