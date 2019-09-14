## Install this package
Add the following dependency to your `pubspec.yaml` file:
```yaml
dependencies:
  sliding_panel: ^0.2.0
```

> Below is the *minimum* code to use the `SlidingPanel` in your project.

* First, import the package.

```dart
import 'package:sliding_panel/sliding_panel.dart';
```

* Then, in `body` of your `Scaffold`, ...

```dart
SlidingPanel(
    content: PanelContent(
        panelContent: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
            children: <Widget>[
            Text('This is a SlidingPanel'),
            ]),
        ),
        bodyContent: Center(
        child: Text('This is a background widget'),
        ),
    ),
    size: PanelSize(
        closedHeight: 100,
        collapsedHeight: 200,
        expandedHeight: 500,
    ),
),
```

This will create something like this:

<br>

<img width="300px" alt="Demo" src="https://github.com/RaviKavaiya/flutter_sliding_panel/blob/master/demo/demo.gif"/>

<br><br>

#### NOTE: In above video, please ignore the bad quality.

So, this is the bare minimum code to implement `SlidingPanel`.

Visit other pages in order to apply advanced features to the panel.

#### The [example](https://github.com/RaviKavaiya/sliding_panel/tree/master/example) covers almost ALL the concepts of this package, please visit and try it!
