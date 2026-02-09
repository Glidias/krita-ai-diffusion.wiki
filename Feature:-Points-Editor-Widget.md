<img width="797" height="632" alt="image" src="https://github.com/user-attachments/assets/6deea79d-d7bb-4322-bca8-6598a3bad022" />

Executable standalone script at (can bind to Ten Scripts hotkey or run via Scripter)
 (NOTE: Doesn't require krita-ai-diffusion plugin.)
:
https://gist.github.com/Glidias/bfdbd56e297b3d69a1d5a02b1d923c2d

Updated script for use in SeC2 Segmentations as well:
https://gist.github.com/Glidias/0e1f0e98eee3e70ec1be2893a0f50407

> Krita api doc
> https://apidoc.krita.maou-maou.fr/
>
> This script uses PointsEditorDialog to collect positive and negative points from user interface in Krita to help run segmentation on current playback-range frames in Krita document
> and immediately replacing the frames in the currently selected transparency mask layer with the segmentation results from a ComfyUI SecNode video segmentation's api node workflow.
> For animation, the current selected transparency mask layer's keyframe at playback head position is used to determine what reference frame to use (from it's Paint Layer), and any drawn mask pixels on that layer can also used to supplement the selection points with reference bounding box/mask to influence the results.
> The current document Selection (if any), can also be used to determine either reference bounding box/mask instead of the drawn mask pixels 
>
> See `# Save meta.json` comment line for customisable options (currently hardcoded)


## Usage:

Provides similar functionality to the Points Editor in https://github.com/kijai/ComfyUI-segment-anything-2/tree/main, but within Krita itself!

This is the first widget currently set up, which is useable in Krita for supplying the points for SAM2 segmentation workflows or any other workflows that could benefit from manual annotation with points.

- Click to add point (positive or negative depending on radio option)
- SHIFT+Click to add other complement point pair (negative or positive depending on radio option)
- SHIFT+MOUSEWheel to zoom in and out
- Ctrl/Command + Click to delete points

You can save/load points to/from json file.

Click on Okay/Close to auto-save positions for next open session. Okay will typically send results to any current workflow in context (if any). Close should conventionally ignore/abort workflows but will still auto-save the positions for use later. Close the window directly with X corner to avoid auto-saving positions.


## Usage in Krita AI Diffusion:

There will be support to add other useful quality-of-life helper menu extension widgets/functions later to various parameter input fields for custom workflow execution (Graph section). (eg. Color selector, prompt file loader, randomise, etc.). A small dropdown button is available at the right hand side of the input field for opening up extra dialog widgets to help retrieve and set up specific parameter values for each respective parameter.

