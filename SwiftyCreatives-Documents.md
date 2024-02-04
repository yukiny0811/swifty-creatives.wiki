## Tutorial

### 1. Create your sketch class

```.swift
class MySketch: Sketch {
    override func draw(encoder: SCEncoder) {
        // write draw functions here
    }
}
```

### 2. Display your sketch with SwiftUI View

```.swift
struct ContentView: View {
    var body: some View {
        SketchView(MySketch())
    }
}
```

