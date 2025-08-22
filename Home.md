## Installation

To install Auto Prompt Schedule in addition to an existing installation of ComfyUI, you need to follow the following steps:

1. goto `ComfyUI/custom_nodes` dir in terminal(cmd). No witchcraft. Simply navigate to the folder in the windows explorer. Then in the explorer header type in cmd, and the terminal will open in this path.
2. Type `git clone https://github.com/ReinerBforartists/comfyui_auto_prompt_schedule`. Wait for the download to finish.
3. Restart ComfyUI

Note that the Auto prompt schedule node does NOT appear in the Comfy manager yet. You can find it in the Text category. Or by a double click and type in Auto Prompt.

## Usage

- Prepare a list of prompts. One line of text is one prompt.
- Paste in your list of prompts into the text field. OR define a path to the text file with your list of prompts. In this case the text in the text prompt is overwritten.
- Connect the Schedule Text output with the Prompt Schedule list of keyframes text field.

A picture says more than a thousand words.

![Explanation](./img/explanation.jpg)


## Example Workflow
The example workflow uses the Prompt Schedule Node from Fizzledorf. It is a batch workflow to generate multiple images from the list of prompts in one go. Paste in your prompt list, turn up the number of runs, press run.

![Explanation](./img/auto_prompt_schedule_example_workflow.png)

The image is the workflow. Right click, save target as ...