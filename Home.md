## Installation

## My First Tooltip

## Tooltip Templates
### Overview
The **Tooltip Template** is a `.tscn` object that defines the layout and appearance of tooltips.

Tooltip Templates must be located in the directory path assigned to `Tooltip Template Dir Path` on the **Tooltip Settings** resource. There must not be any Objects or Resources in the directory other than the Tooltip Templates.

The first template in the directory is the default template, used when `Tooltip Template Path` on a **Tooltip Trigger** is empty. The default template in **tooltips_pro/examples/tooltip_templates** has an exclamation mark at the beginning of its name so that it is listed first.

### Template Structure
At its simplest, a Tooltip Template is composed of two parts: A root `Control` node with `tooltip_template.tscn` attached, and a `RichTextLabel` child for the content of the tooltip. 

If the template has **Can Lock** enabled, there is additional setup to be aware of that will allow the automatically connected `mouse_entered` and `mouse_exited` signals to work as expected. 
* The root `Control` node **Mouse > Filter** parameter is automatically toggled between `Ignore` and `Stop` based on the **Lock State**.
* Any UI element used for a nested tooltip trigger (for example, `Button` or `RichTextLabel`) must have its **Mouse > Filter** parameter set to `Pass (Propagate Up)`.
* All other UI elements should have **Mouse > Filter** set to `Ignore`.

> **NOTE**: If a locked tooltip is not behaving correctly (ie. closing when it shouldn't, or nested tooltip triggers not working) then this is most likely caused by one or more of the UI elements in the template having its **Mouse > Filter** set to `Stop`, and interfering with the mouse signals.

## Tooltip Triggers