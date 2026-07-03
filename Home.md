# Welcome to the Bevy Rui Wiki

**Bevy Rui** is a User Interface (UI) library for the Bevy Engine designed to offer the flexibility of Bevy's native nodes, combined with the ergonomics and development speed of Immediate Mode libraries, all while maintaining a highly efficient Retained Mode paradigm.

This guide will help you take your first steps and get familiar with all the widgets at your disposal.

---

## 1. Initial Setup

To start using `bevy_rui`, you need to add the main plugin to your Bevy app and set up at least one camera.

```rust
use bevy::prelude::*;
use bevy_rui::{RuiPlugin, widgets::RuiBuilderExt, widgets::RuiRootBuilderExt};

fn main() {
    App::new()
        .add_plugins(DefaultPlugins)
        .add_plugins(RuiPlugin) // <-- Add the Plugin
        .add_systems(Startup, setup)
        .run();
}

fn setup(mut commands: Commands) {
    // 1. You need a 2D camera to see the UI
    commands.spawn(Camera2d);

    // 2. Optional: A background color for the screen
    commands.insert_resource(ClearColor(Color::srgb(0.1, 0.1, 0.1)));
}
```

---

## 2. Creating the UI Root

Bevy Rui uses the `RuiRootBuilderExt` trait on `Commands` to generate the main container, and `RuiBuilderExt` to nest children.

```rust
fn setup(mut commands: Commands) {
    commands.spawn(Camera2d);

    // Creates the root node that takes up the entire screen
    commands.rui_root(|n| {
        // Modifier: Here you can edit any property of the Bevy Node component
        n.padding = UiRect::all(Val::Px(20.0));
    }, |ui| {
        // 'ui' is the ChildSpawnerCommands where you'll build your interface
        ui.label("Hello, Bevy Rui!", |_, _|{});
    });
}
```

---

## 3. Main Layouts

The library provides ready-to-use Flexbox containers:

- `vbox`: Vertical box (Column).
- `hbox`: Horizontal box (Row).

Both containers expand to `100%` of their parent by default. **Note:** If you need them to wrap their content (Wrap Content), make sure to set `n.width = Val::Auto` and `n.height = Val::Auto` in the modifier closure.

```rust
ui.vbox(|n| {
    n.width = Val::Auto; // Prevents taking 100% of the screen width
    n.height = Val::Auto; // Prevents taking 100% of the screen height
    n.align_items = AlignItems::Center; // Center children
}, |column| {
    
    column.label("Main Menu", |font, color| {
        font.font_size = bevy::prelude::FontSize::Px(30.0);
        color.0 = Color::WHITE;
    });

    column.hbox(|n| {
        n.margin = UiRect::top(Val::Px(20.0));
        n.width = Val::Auto;
        n.height = Val::Auto;
    }, |row| {
        row.button(|_|{}, |b| { b.label("Play", |_,_|{}); });
        row.button(|_|{}, |b| { b.label("Options", |_,_|{}); });
    });
});
```

---

## 4. Widget Catalog

Bevy Rui features multiple ready-to-use widgets:

### Buttons and Labels
```rust
ui.button(|n| { n.width = Val::Px(120.0); }, |b| {
    b.label("Click here", |_,_|{});
});
```

### Text Inputs
```rust
// Standard Input
ui.textbox("Type your name...", |_, _, _|{});

// Multiline Input (Text Area)
ui.multiline_textbox("Type your message...", |n, _, _|{
    n.height = Val::Px(100.0);
});
```

### Value Controls
```rust
ui.checkbox("Enable VSync", true, |_|{});
ui.slider(0.0, 100.0, 50.0, |_|{});
ui.dropdown("Select Difficulty", &["Easy", "Normal", "Hard"], |_|{});
```

### Special Containers
```rust
// Accordion (Collapsible)
ui.accordion("Advanced Options", |_|{}, |acc| {
    acc.checkbox("God Mode", false, |_|{});
});

// Tabs
ui.tabs(0, |_|{}, |tabs| {
    tabs.tab("Tab 1", true, |_,_|{}, |content| {
        content.label("Content 1", |_,_|{});
    });
    tabs.tab("Tab 2", false, |_,_|{}, |content| {
        content.label("Content 2 (Unclosable)", |_,_|{});
    });
});

// ScrollView
ui.scrollview(|_|{}, |scroll| {
    for i in 0..50 {
        scroll.label(&format!("Item {}", i), |_,_|{});
    }
});

// Progress Bar
ui.progress_bar(0.0, 100.0, 75.0, |n| {
    n.width = Val::Px(200.0);
});
```

---

## 5. Windows and Dialogs

Bevy Rui allows simulating floating windows that can be closed (draggable behavior depending on future configuration).

```rust
// Basic Window
ui.window("My Window", true, |_|{}, |win, entity| {
    win.label("Inner content", |_,_|{});
});
```

**Native File Dialogs:**
There is an included file explorer to open or save data:
```rust
use bevy_rui::widgets::file_dialog::{spawn_file_dialog, FileDialogMode};

// 'parent' is the &mut ChildSpawnerCommands
spawn_file_dialog(
    parent, 
    "Save Game", 
    FileDialogMode::Save, 
    std::env::current_dir().unwrap(), 
    None, // Root directory boundary (optional)
    vec![] // Filters
);
```

---

## 6. Video Game HUDs (CanvasLayer) & Anchors

If you need to draw a HUD (Lives, Coins, Minimap) over your 3D or 2D game, use the `canvas_layer`. This tells Bevy Rui that the interface will be drawn exclusively on a specific UI camera, ignoring clicks on empty spaces so they don't interfere with the underlying game.

To **anchor** elements in specific areas of the screen (like Top-Left, Bottom-Right, or Top-Center), you use `PositionType::Absolute` along with `left`, `right`, `top`, and `bottom` properties. Setting `margin = UiRect::horizontal(Val::Auto)` allows you to perfectly center an element horizontally.

```rust
let ui_camera = commands.spawn((
    Camera2d,
    Camera { order: 1, clear_color: ClearColorConfig::None, ..default() },
)).id();

// ...
root.canvas_layer(ui_camera, |_|{}, |canvas| {
    
    // Anchor: Top-Left (e.g. Lives, Score)
    canvas.hbox(|n| {
        n.position_type = PositionType::Absolute;
        n.left = Val::Px(20.0);
        n.top = Val::Px(20.0);
        n.width = Val::Auto;
        n.height = Val::Auto;
    }, |hud| {
        hud.label("Lives: 3", |_,_|{});
    });

    // Anchor: Top-Center (e.g. Timer, World)
    canvas.hbox(|n| {
        n.position_type = PositionType::Absolute;
        n.left = Val::Px(0.0);
        n.right = Val::Px(0.0);
        n.top = Val::Px(20.0);
        n.margin = UiRect::horizontal(Val::Auto); // Centers the box horizontally
        n.width = Val::Auto;
        n.height = Val::Auto;
    }, |hud| {
        hud.label("TIME 400", |_,_|{});
    });
});
```

---

## 7. Developer Tools

Bevy Rui comes with powerful tools for building editors:
- **`code_editor`**: A code editor with line numbers and auto-scroll.
- **`color_picker`**: An interactive RGBA color picker.
- **`dock_split_vertical` / `dock_panel`**: A docking system to create splittable panels styled like Blender/VSCode.

---

## 8. Theming

All visual aspects of Bevy Rui are controlled by the `RuiTheme` resource. **Theming is 100% complete for all game-oriented widgets.** You can apply custom Ninepatch textures to Sliders, Progress Bars, Checkboxes, Scrollbars, Tabs, Buttons, and Panels.

```rust
use bevy_rui::theme::RuiTheme;

let mut my_theme = RuiTheme::default();
my_theme.color_button_normal = Color::srgb(0.2, 0.4, 0.8);
my_theme.border_radius_button = BorderRadius::all(Val::Px(8.0));

// Adding a custom texture to the progress bar fill:
// my_theme.image_progress_bar_fill = Some(asset_server.load("ui/green_bar.png"));
// my_theme.progress_bar_fill_margin = 4.0; // 4px Ninepatch margin

commands.insert_resource(my_theme);
```