## Install this package
Add the following dependency to your `pubspec.yaml` file:
```yaml
dependencies:
  sliding_panel: ^0.5.0+2
```

> Below is the *minimum* code to use the `SlidingPanel` in your project.

* First, import the package.

```dart
import 'package:sliding_panel/sliding_panel.dart';
```

* Then, create a `PanelController`, to manage the panel.

```dart
PanelController pc;
```

* Initialize the controller in `initState()`.

```dart
pc = PanelController();
```

* Then, in `body` of your `Scaffold`, ...

```dart
SlidingPanel(
    panelController: pc,
    content: PanelContent(
        headerWidget: PanelHeaderWidget(
            headerContent: Padding(
                padding: const EdgeInsets.all(16.0),
                child: Text(
                    'This is a SlidingPanel',
                    style: Theme.of(context).textTheme.title,
                ),
            ),
        ),
        panelContent: (context, scrollController) {
            return ListView(
                controller: scrollController,
                children: List.generate(20, (i) {
                    return ListTile(
                        title: Text('Item : ${i + 1}'),
                    );
                }).toList(),
            );
        },
        bodyContent: Center(
            child: RaisedButton(
                onPressed: () {
                pc.collapse();
                },
                child: Text('Open the panel'),
            ),
        ),
    ),
    size: PanelSize(closedHeight: 0.0),
),
```

This will create something like this:

<br>

<img width="300px" alt="Demo" src="https://github.com/RaviKavaiya/sliding_panel/blob/master/demo/demo.gif"/>

<br><br>

So, this is the bare minimum code to implement `SlidingPanel`.
Note that PanelController is not compulsory to open/close the panel. In above example, if you set `closedHeight` to a value > 0.0, the panel will be visible.

Visit other pages in order to apply advanced features to the panel.

#### The [example](https://github.com/RaviKavaiya/sliding_panel/tree/master/example) covers almost ALL the concepts of this package, please visit and try it!