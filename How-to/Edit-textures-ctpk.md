# Edit the textures (`.ctpk`)

Extract the game's `.ctpk` textures, edit the images that contain Japanese text, and put them back in the `romfs`. Format details: [CTPK-format](CTPK-format). The list of textures to translate is on the same page.

Prerequisites: an extracted game with a `modified/` copy ([Extract-the-ROM](Extract-the-ROM)), [Kuriimu2](https://github.com/FanTranslatorsInternational/Kuriimu2) and an image editor (the repository keeps its sources as GIMP `.xcf` files in `pics/`).

## 1. Decompress the `.ctpk` files

The `.ctpk` files of the romfs are compressed. This creates a `xxx_decompressed.ctpk` next to each of them:

```powershell
python .\scripts\ctpk_batch_extract.py .\modified\romfs\
```

Files that already have `_decompressed` in their name are ignored, so the command can be repeated.

## 2. Export the images

With Kuriimu2, batch-extract the decompressed files:

1. `Tools > Batch Extractor`
2. select the **CTPK** plugin
3. choose **Sub Directories**
4. input folder: `.\modified\romfs\`, output folder: an empty `ctpk_extracted` folder you created

The tool probably crashes at the end of the batch when it is given more than one folder. Kill it if necessary.

## 3. Edit the images

Edit the exported images in your editor. Keep the size and the format of each image. Keep your source files (`.xcf`) in `pics/`.

## 4. Put the images back

Open the `xxx_decompressed.ctpk` in Kuriimu2, replace the image, and save it in place. (This step is done by hand in Kuriimu2 and is not covered by a script.)

## 5. Recompress

Turn every `xxx_decompressed.ctpk` back into the `.ctpk` the game loads. Either script does the same thing:

```powershell
python .\scripts\ctpk_batch_recompress.py .\modified\romfs\
```

or

```powershell
python .\scripts\ctpk_batch_extract.py .\modified\romfs\ --recompress
```

Then rebuild the romfs and the game: [Rebuild-the-ROM](Rebuild-the-ROM) (step 3 onward, no need to redo the strings if they did not change).

## Note

The recompression overwrites the original `.ctpk` for **every** `_decompressed` file, edited or not. The result decompresses to the same data for a file you did not touch, so this is harmless.
