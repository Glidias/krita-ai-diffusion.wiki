<img width="825" height="736" alt="image" src="https://github.com/user-attachments/assets/5aa25a83-5adc-4ea9-9517-111805dde0ed" />

Executable standalone script at :
https://gist.github.com/Glidias/bfdbd56e297b3d69a1d5a02b1d923c2d

## Usage:

Provides similar functionality to the Points Editor in https://github.com/kijai/ComfyUI-segment-anything-2/tree/main, but within Krita itself!

This is the first widget, which is useable in Krita for supplying the points for for SAM2 segmentation!

- Click to add point (positive or negative depending on radio option)
- SHIFT+Click to add other complement point pair (negative or positive depending on radio option)
- SHIFT+MOUSEWheel to zoom in and out
- Ctrl/Command + Click to delete points

You can save/load points to/from json file.

Click on Okay/Close to auto-save results for next open session. Okay will conentioally send results to any workflow (if any). Close should conventionally ignore/abort workflows but still auto-save the results for use later. Close the window directly with X corner to avoid auto-saving results.


## Usage in Krita:

There will be support to add other useful quality-of-life helper menu extension widgets/functions later to various parameter input fields for custom workflow execution (Graph section). (eg. Color selector, prompt file loader, randomise, etc.). A small dropdown button is available at the right hand side of the input field for opening up extra dialog widgets to help retrieve and set up specific parameter values for each respective parameter.

