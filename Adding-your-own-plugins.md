# Implementation
> [!IMPORTANT]
> Currently there is no way to just drag and drop files and have ReBlock auto-detect it. To add your own plugins to the ReBlock home screen, you will have to modify ReBlock's original code. You will have to also use the source version of ReBlock then compile it all once you're finished modifying `reblockmain.ps1`.

1. Go to the `plugins` folder. Name your folder whatever and then save it. Drag your desired files into it.
![Screenshot 2024-09-11 203756](https://github.com/user-attachments/assets/7b166623-5d99-4b4b-bde5-becad4032819)

2. Now open `reblockmain.ps1`. Scroll down until you find the tool select part of the menu (should be around line 150). You'll want to add a new line to the already existing code. Here's a template you can use for it:

`1      Write-Host "0  | plugin_name              | v1.0           | TOOL DESCRIPTION HERE                                                           | Publisher Name"`

![Screenshot 2024-09-11 204357](https://github.com/user-attachments/assets/75b98ec2-a17b-4e49-9301-687f8804a362)

3. You'll now need to add an extra choice to the choice selection UI. Go to the `$Choices` variable and add an extra number (ex. if there is `&6`, add `&7`). If the number exceeds `&9`, you won't be able to bind a key to that as only keys 0-9 are bindable (at least not without some trickery I don't know of). You'll have to either make the CLI open a new instance or figure out a way to add a new page, which is a little complicated. If not, you will just be able to add an extra choice argument. It should look similarly to the image below:

![Screenshot 2024-09-11 205646](https://github.com/user-attachments/assets/5fb92ff4-ac1a-433e-93db-4f250c06f4b6)

# Recompile ReBlock
To recompile ReBlock and your plugin with it, you will have to use a program such as PS2EXE. To compile batch files, you will have to use some type of batch compiler. I'm not gonna mention anything about the one I'm using as it was, let's say... not legally obtained through normal means. Take that however you want. 😉