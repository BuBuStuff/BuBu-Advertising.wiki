### Exporting the Image
Export the ad image following this naming scheme:
```
{number}.png
```
where ```{number}``` refers to an integer greater than the current largest number used for another image of that type by 1. The exported file must use the Portable Network Graphics (.png) file extension.

### Uploading the Image
Copy the image into the relevant folder according to its type:

| Type | Path |
| - | - |
| Banner | media/banner |
| Large Box | media/large_box |

### Assigning Images with a URL or Script

1. Open the script at ```scripts/asc.js```.
2. Add the following line of code into the relevant array including the image type in its name: 
```
{image: "image.png", url: "https://www.example.com"},
```
3. Replace "image" with the name of the newly added image file and replace the example URL with the URL you want the ad to link to. You can use the ```javascript:``` URL protocol to run JavaScript when the ad is clicked.

The rest will be done automatically.

> [!NOTE]
> It is absolutely necessary that the image is a Portable Network Graphics (PNG) file. BuBu Advertising will not run properly if the image is in any other format.

Next: [Implementation](implementation)