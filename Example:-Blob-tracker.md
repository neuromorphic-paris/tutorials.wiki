The Blob Tracker example implements an object tracker based on Gaussian blobs. It illustrates a technique for drawing polygons on top of an other display.

It focuses on the following Tarsier handlers:
- [MaskIsolated](https://github.com/neuromorphic-paris/tarsier/wiki/MaskIsolated)
- [Replicate](https://github.com/neuromorphic-paris/tarsier/wiki/Replicate)
- [TrackBlobs](https://github.com/neuromorphic-paris/tarsier/wiki/TrackBlobs)

It also uses the [BlobDisplay](https://github.com/neuromorphic-paris/chameleon/wiki/blobDisplay) from the Chameleon library.

We aim at creating a change detection display with ellipses drawn on top to show the blob trackers. We are going to use two blob displays: one for the trackers on the visible layer, and one for the trackers on the hidden layer. The blob display must be shaped after the change detection display. We use the `onPaintAreaChanged` callback to change the blob display position and size whenever the change detection display is modified. The `Timer` must trigger both the change detection display and the blob display. The latter is trigger with the `update` function.

The *main.qml* file contains:

```qml
import QtQuick 2.3
import QtQuick.Layouts 1.1
import BackgroundCleaner 1.0
import ChangeDetectionDisplay 1.0
import BlobDisplay 1.0

Item {
    id: root
    visible: true
    width: 304
    height: 240

    Timer {
        interval: 20
        running: true
        repeat: true
        onTriggered: {
            backgroundCleaner.triggerDraw();
            changeDetectionDisplay.triggerDraw();
            hiddenBlobDisplay.update();
            blobDisplay.update();
        }
    }

    BackgroundCleaner {
        id: backgroundCleaner
        anchors.fill: parent
        color: "#000000"
    }

    ChangeDetectionDisplay {
        objectName: "changeDetectionDisplay"
        id: changeDetectionDisplay
        anchors.fill: parent
        canvasSize: "304x240"
        decay: 5e5
        initialTimestamp: 0
        onPaintAreaChanged: {
            blobDisplay.width = paintArea.width
            blobDisplay.height = paintArea.height
            blobDisplay.x = paintArea.x
            blobDisplay.y = paintArea.y
            hiddenBlobDisplay.width = paintArea.width
            hiddenBlobDisplay.height = paintArea.height
            hiddenBlobDisplay.x = paintArea.x
            hiddenBlobDisplay.y = paintArea.y
        }
    }

    BlobDisplay {
        objectName: "hiddenBlobDisplay"
        id: hiddenBlobDisplay
        canvasSize: "304x240"
        strokeColor: "#ff5b5a"
        strokeThickness: 1
        fillColor: "#33ff5b5a"
    }

    BlobDisplay {
        objectName: "blobDisplay"
        id: blobDisplay
        canvasSize: "304x240"
        strokeColor: "#00cb56"
        strokeThickness: 1
        fillColor: "#3300cb56"
    }
}
```

