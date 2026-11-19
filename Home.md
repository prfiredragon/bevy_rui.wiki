# Welcome to the Bevy Rui Wiki

**Bevy Rui (`bevy_rui`)** is a Retained Mode UI widget library for **Bevy 0.20** designed to combine the flexibility of Bevy's native ECS UI nodes with an ergonomic builder API—supporting both **Desktop / IDE applications** and **9-slice textured Video Game UIs & HUDs**.

- **crates.io**: <https://crates.io/crates/bevy_rui>
- **docs.rs**: <https://docs.rs/bevy_rui/0.1.7/bevy_rui/>
- **Repository**: <https://github.com/prfiredragon/bevy_rui>

---

## 1. Installation & Initial Setup

Add `bevy` and `bevy_rui` to your `Cargo.toml` (Rust `edition = "2024"`):

```toml
[package]
name = "my_bevy_rui_app"
version = "0.1.0"
edition = "2024"

[dependencies]
bevy = "0.20.1"
bevy_rui = "0.1.7"
```

Then add `RuiPlugin` to your Bevy `App` and spawn a `Camera2d`:

```rust
use bevy::{prelude::*, text::FontSize, ui_widgets::Activate};
use bevy_rui::prelude::*;

fn main() {
    App::new()
        .add_plugins(DefaultPlugins)
        .add_plugins(RuiPlugin)
        .add_systems(Startup, setup)
        .run();
}

fn setup(mut commands: Commands) {
    // 1. Spawn a 2D camera to render the UI
    commands.spawn(Camera2d);

    // 2. Optional: Background clear color
    commands.insert_resource(ClearColor(Color::srgb(0.1, 0.1, 0.1)));
}
```

---

## 2. Creating the UI Root & `.reborrow()`

`bevy_rui` uses `commands.rui_root(...)` to create a full-screen root flex container. Inside any child closure (`ui: &mut ChildSpawnerCommands`), **always call `ui.reborrow()`** when spawning sibling widgets:

```rust
fn setup(mut commands: Commands) {
    commands.spawn(Camera2d);

    commands.rui_root(
        |n| {
            n.padding = UiRect::all(Val::Px(20.0));
        },
        |ui| {
            ui.reborrow().label("Hello, Bevy Rui!", |font, color| {
                font.font_size = FontSize::Px(24.0);
                color.0 = Color::WHITE;
            });
        },
    );
}
```

---

## 3. Main Layouts (`vbox` & `hbox`)

- `vbox`: Vertical flex container (`FlexDirection::Column`).
- `hbox`: Horizontal flex container (`FlexDirection::Row`).

Both containers expand to `100%` of their parent by default. Set `n.width = Val::Auto` and `n.height = Val::Auto` in the modifier closure if you want them to wrap their content:

```rust
ui.reborrow().vbox(
    |n| {
        n.width = Val::Auto;
        n.height = Val::Auto;
        n.align_items = AlignItems::Center;
        n.row_gap = Val::Px(12.0);
    },
    |column| {
        let mut col = column.reborrow();

        col.reborrow().label("Main Menu", |font, color| {
            font.font_size = FontSize::Px(30.0);
            color.0 = Color::WHITE;
        });

        col.reborrow().hbox(
            |n| {
                n.margin = UiRect::top(Val::Px(12.0));
                n.column_gap = Val::Px(10.0);
                n.width = Val::Auto;
                n.height = Val::Auto;
            },
            |row| {
                let mut r = row.reborrow();
                r.reborrow()
                    .button(|_| {}, |b| {
                        b.reborrow().label("Play", |_, _| {});
                    })
                    .observe(|_: On<Activate>| info!("Play clicked!"));

                r.reborrow()
                    .button(|_| {}, |b| {
                        b.reborrow().label("Options", |_, _| {});
                    })
                    .observe(|_: On<Activate>| info!("Options clicked!"));
            },
        );
    },
);
```

---

## 4. Widget Catalog (24 Modules)

### Buttons & Labels (with Click Observers)

```rust
use bevy::ui_widgets::Activate;

ui.reborrow()
    .button(
        |n| {
            n.width = Val::Px(140.0);
            n.height = Val::Px(40.0);
        },
        |b| {
            b.reborrow()
                .label("Click here", |f, _| f.font_size = FontSize::Px(16.0))
                .insert(RuiThemeElement::ButtonText);
        },
    )
    .observe(|_: On<Activate>| {
        info!("Button clicked!");
    });
```

### Text Inputs

```rust
let mut c = ui.reborrow();

// Single-line input
c.reborrow().textbox("Type your name...", |_, _, _| {});

// Multiline input (Text Area)
c.reborrow().multiline_textbox("Type your message...", |n, _, _| {
    n.height = Val::Px(100.0);
});
```

### Value Controls & Reactive Queries

```rust
let mut c = ui.reborrow();
c.reborrow().checkbox("Enable VSync", true, |_| {});
c.reborrow().slider(0.0, 100.0, 50.0, |_| {});
c.reborrow().dropdown("Easy", &["Easy", "Normal", "Hard"], |_| {});
```

Read live changes in any `Update` system:

```rust
fn read_controls(
    q_slider: Query<&RuiSlider, Changed<RuiSlider>>,
    q_checkbox: Query<&RuiCheckbox, Changed<RuiCheckbox>>,
    q_dropdown: Query<&RuiDropdown, Changed<RuiDropdown>>,
    q_textbox: Query<&RuiTextbox, Changed<RuiTextbox>>,
) {
    for s in &q_slider { info!("Slider: {}", s.value); }
    for cb in &q_checkbox { info!("Checkbox: {}", cb.checked); }
    for dd in &q_dropdown { info!("Selected: {}", dd.selected); }
    for tb in &q_textbox { info!("Text: {}", tb.text); }
}
```

### Special Containers

```rust
let mut c = ui.reborrow();

// Accordion (Collapsible)
c.reborrow().accordion("Advanced Options", |_| {}, |acc| {
    acc.reborrow().checkbox("God Mode", false, |_| {});
});

// Tabs: tabs.tab(label, closable, modifier, content)
c.reborrow().tabs(0, |_| {}, |tabs| {
    tabs.tab("Tab 1", true, |_, _| {}, |content| {
        content.reborrow().label("Content 1", |_, _| {});
    });
    tabs.tab("Tab 2", false, |_, _| {}, |content| {
        content.reborrow().label("Content 2 (Unclosable)", |_, _| {});
    });
});

// ScrollView
c.reborrow().scrollview(|n| n.height = Val::Px(160.0), |scroll| {
    for i in 0..50 {
        scroll.reborrow().label(&format!("Item {}", i), |_, _| {});
    }
});

// Progress Bar
c.reborrow().progress_bar(0.0, 100.0, 75.0, |n| {
    n.width = Val::Px(200.0);
});
```

### Menus, Context Menus & Tooltips

- **`menu_bar` / `submenu` / `menu_item`**: Top application menu bars with `RuiIcon` icons and `On<Activate>` observers.
- **`context_menu` / `context_menu_item`**: Right-click popup menus attached to a parent container.
- **`.tooltip("Helpful text")`**: Chainable onto any widget's returned `EntityCommands` via `TooltipExt`.

---

## 5. Draggable Windows & File Dialogs

Windows are draggable and optionally closable (`closable: bool`):

```rust
ui.reborrow().window(
    "My Window",
    true,
    |n| {
        n.width = Val::Px(360.0);
        n.left = Val::Auto;
        n.top = Val::Auto;
    },
    |win, _entity| {
        win.reborrow().label("Inner content", |_, _| {});
    },
);
```

**Native File Dialogs** (reads results via `MessageReader<RuiFileSelected>` / `MessageReader<RuiFileCanceled>` in Bevy 0.20):

```rust
use bevy_rui::prelude::*;

// 'parent' is &mut ChildSpawnerCommands
spawn_file_dialog(
    parent,
    "Save Game",
    FileDialogMode::Save,
    std::env::current_dir().unwrap(),
    None,   // Optional root directory boundary
    vec![], // Optional Vec<FileFilter>
);
```

---

## 6. Video Game HUDs (`canvas_layer`) & Anchors

To draw a HUD (Lives, Coins, Minimap) over your 3D or 2D game, use `canvas_layer` targeting a dedicated UI camera. Empty areas ignore pointer events so clicks pass through to your game world.

Use `PositionType::Absolute` with `left`, `right`, `top`, and `bottom` to anchor elements, and `margin = UiRect::horizontal(Val::Auto)` to center horizontally:

```rust
let ui_camera = commands.spawn((
    Camera2d,
    Msaa::Off,
    Camera { order: 1, clear_color: ClearColorConfig::None, ..default() },
)).id();

// Inside commands.rui_root(...):
root.reborrow().canvas_layer(ui_camera, |_| {}, |canvas| {
    let mut hud_root = canvas.reborrow();

    // Anchor: Top-Left (e.g. Lives, Score)
    hud_root.reborrow().hbox(
        |n| {
            n.position_type = PositionType::Absolute;
            n.left = Val::Px(20.0);
            n.top = Val::Px(20.0);
            n.width = Val::Auto;
            n.height = Val::Auto;
        },
        |hud| {
            hud.reborrow().label("Lives: 3", |_, _| {});
        },
    );

    // Anchor: Top-Center (e.g. Timer, World)
    hud_root.reborrow().hbox(
        |n| {
            n.position_type = PositionType::Absolute;
            n.left = Val::Px(0.0);
            n.right = Val::Px(0.0);
            n.top = Val::Px(20.0);
            n.margin = UiRect::horizontal(Val::Auto);
            n.width = Val::Auto;
            n.height = Val::Auto;
        },
        |hud| {
            hud.reborrow().label("TIME 400", |_, _| {});
        },
    );
});
```

---

## 7. Editor, IDE & Debugging Tools

- **`code_editor`**: Syntax-highlighted multi-line editor powered by `ropey` and `syntect` (`"rs"`, `"toml"`, `"json"`, `"wgsl"`, `"lua"`, `"py"`).
- **`color_picker`**: Interactive 2D SV + Hue + Alpha color picker.
- **`docks` & `resizer`**: `dock_split_horizontal`, `dock_split_vertical`, `dock_panel`, and draggable `resizer` splitters for Blender/VS Code-style editors.
- **`viewport`**: Synchronizes a 2D or 3D camera's physical `Viewport` with a UI node's layout bounds.
- **`clipboard`**: System clipboard resource (`NonSendMut<RuiClipboard>`).
- **`debug_colors`**: `RuiDebugColorPlugin` for outlining UI layout bounds.

---

## 8. Theming & 9-Slice Game Textures

All visual styling is controlled by the `RuiTheme` resource. You can customize colors, borders, border radii, and 9-slice textures (`image_*` + `*_margin`) for Panels, Windows, Buttons, Textboxes, Checkboxes, Sliders, Progress Bars, Scrollbars, and Tabs.

For pixel-crisp 9-slice game UIs, use `DefaultPlugins.set(ImagePlugin::default_nearest())`:

```rust
let mut my_theme = RuiTheme::default();
my_theme.color_button_normal = Color::srgb(0.2, 0.4, 0.8);
my_theme.border_radius_button = BorderRadius::all(Val::Px(8.0));

// Example 9-slice texture for progress bar fill:
// my_theme.image_progress_bar_fill = Some(asset_server.load("ui/green_bar.png"));
// my_theme.progress_bar_fill_margin = 4.0; // 4px 9-slice margin

commands.insert_resource(my_theme);
```
