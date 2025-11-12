After reading this page, the best way to learn the fundamentals is to explore the example scenes included in the plugin, along with the in-editor documentation (accessible as tooltips on properties in the inspector).

## Installation
After enabling the plugin in your Godot project, you must reload the editor using **Project > Reload Current Project**, so that the **Input Map** refreshes correctly.

The `res:\addons\tooltips_pro\examples` folder is not required, but it's strongly recommended that you keep it for reference.

There are optional features (see example scenes for their function) that can be disabled by removing their Action from the **Input Map**:
* **Tooltip Pinning**: `pin_tooltip`
* **Tooltip Dismissing**: `dismiss_tooltip` 

## My First Tooltip
### Create the Tooltip Template
1. Create a folder in the project root (`res://`) named `my_tooltip_templates` and copy that path. In `res://addons/tooltips_pro/resources/tooltip_settings.tres`, paste that path into **Templates > Tooltip Template Dir Path**.
2. In `res://my_tooltip_templates/`, create a new **User Interface** scene named `first_tooltip_template`.
3. Attach the `tooltip_template.gd` script to the root Control node named `FirstTooltipTemplate`.
4. Change the root node to a Panel Container using **Change Type...**, then create a RichTextLabel child node.
5. On the RichTextLabel, enable **Fit Content** and set **Autowrap Mode** to `Off`. Set **Control > Mouse > Filter** to `Ignore`.
6. Select the FirstTooltipTemplate root node and disable **Can Lock**. Drag the RichTextLabel to **Content Labels** (or manually create a new **Content Labels** array element and select the RichTextLabel with Tooltip Trigger attached.)

### Create the Tooltip Trigger
1. Create a new **User Interface** scene.
2. Add a **Button** Child Node to the Control root and move it to the center of the window.
3. Attach the `tooltip_trigger.gd` script to the **Button**.
4. Create a new element in the **Content > Tooltip Strings** array. Write in `This is a tooltip.`
5. Run the scene and mouse over the button to trigger the tooltip.
6. Have fun designing beautiful tooltip templates using Godot's UI system, and exploring the different positioning settings on the Tooltip Trigger!

## Tooltip Templates
### Overview
The **Tooltip Template** is a `.tscn` object that defines the layout and appearance of tooltips.

Tooltip Templates must be located in the directory path assigned to `Tooltip Template Dir Path` on the **Tooltip Settings** resource.

The first template in the directory is the default template, used when `Tooltip Template Path` on a **Tooltip Trigger** is empty. The default template in **tooltips_pro/examples/tooltip_templates** has an exclamation mark at the beginning of its name so that it is listed first.

### Template Structure
At its simplest, a Tooltip Template is composed of two parts: A root `Control` node with `tooltip_template.gd` attached, and a `RichTextLabel` child for the content of the tooltip. 

If the template has **Can Lock** enabled, there is additional setup to be aware of that will allow the automatically connected `mouse_entered` and `mouse_exited` signals to work as expected. 
* The root `Control` node **Mouse > Filter** parameter is automatically toggled between `Ignore` and `Stop` based on the **Lock State**.
* Any UI element used for a nested tooltip trigger (for example, `Button` or `RichTextLabel`) must have its **Mouse > Filter** parameter set to `Pass (Propagate Up)`.
* All other UI elements should have **Mouse > Filter** set to `Ignore`.

> **NOTE**: If a locked tooltip is not behaving correctly (ie. closing when it shouldn't, or nested tooltip triggers not working) then this is most likely caused by one or more of the UI elements in the template having its **Mouse > Filter** set to `Stop`, and interfering with the mouse signals.

## Tooltip Triggers
### Overview
The **Tooltip Trigger** is used to set the positioning and content of tooltips. It is attached to the node you want to trigger a tooltip when moused over.

Tooltip Triggers work with the **Tooltip Manager** to instantiate a new tooltip and position it according to the settings on the Tooltip Trigger. The content defined in **Tooltip Strings** is then passed to the **Tooltip Template** to be set on its `RichTextLabel(s)`.

### 2D Nodes
For Node2D tooltips, the **Tooltip Trigger** script must be attached to a node that inherits from **CollisionObject2D**, such as **StaticBody2D**.

**CollisionObject2D > Input > Pickable** must be `true` for tooltips to trigger.

### 3D Nodes
For Node3D tooltips, the **Tooltip Trigger** script must be attached to a node that inherits from **CollisionObject3D**, such as **StaticBody3D**.

When using a **SubViewport** to display 3D objects in the UI, **Viewport > Physics > Object Picking** must be `true` for tooltips to trigger.

### RichTextLabel Nodes
Tooltip Triggers on RichTextLabels are set up differently from other nodes. The BBCode meta tag `[tooltip]` (actually substituted for Godot's `[url]`) and its related signals (`meta_hover_started` and `meta_hover_ended`) are used to trigger the tooltip on the tag's enclosed text.

With a **Tooltip Trigger** attached, tooltips are triggered in a BBCode enabled RichtextLabel's **Text** like so: `This [tooltip=my_unique_id]text link[/tooltip] opens a tooltip.` You can use the `[tooltip]` tag multiple times in one RichTextLabel, and also put it around the `[img]` tag.

A RichTextLabel trigger's **Tooltip Strings** are not used. Instead, the string content of the tooltip are set in a dictionary in the `tooltip_link_data.gd` script. The unique ID set in the [tooltip] BBCode tag determines which strings in the dictionary to use.

> **NOTE**: See `text_links_example_scene.tscn` for further reference.