# How to install?

The install process should be very simple if you have just downloaded the release from this repository. (check screenshot below)

![hCaptcha Download](https://jpn-software.com/assets/github/hcaptcha/1.png)

If you downloaded the source code directly, you just need to do one more step and you are ready to go.

***
Now that you got the **hCaptcha Addon** downloaded, proceed to the next step.

## Upload
You can now use _FileZilla_ or _WinSCP_ to upload the archive in your **BF** remote installation path, the path should be: `<HOME_DIR>/content/addons`.
I am going to use _FileZilla_ this time, just drag-and-drop the archive into the _addons_ folder.

![FileZilla Addon Uploaded](https://jpn-software.com/assets/github/hcaptcha/2.png)

That should be it, moving on to the next step.

## Unpack the archive
You can now connect to your web panel, use the integrated file manager and unpack the archive.

> **NOTE:** Not all of you might have a web panel so not everyone can extract it from the server, if that's your case too, just unpack the archive before uploading it on the server, and then upload the folder called `hCaptcha` into the addons folder.

I am going to use the panel that I have installed on the server (_CWP_)

![CWP Login](https://jpn-software.com/assets/github/hcaptcha/3.png)

Just fill in your details, and you just click _Connect_

![CWP Main UI](https://jpn-software.com/assets/github/hcaptcha/4.png)

Now just navigate into the addons folder and extract the archive.

![CWP File Manager Extract](https://jpn-software.com/assets/github/hcaptcha/5.png)

### Not using a web panel?
That will be no problem, because you can always extract it directly from your PC.

[https://jpn-software.com/assets/github/hcaptcha/6.png](Extracted Folder)

Now you just need to normally upload that on your server.

# Configuration
Now that we got over that part, we can now move on. Login into BillingFox admin area and navigate into **Addons**.

If you successfully downloaded and uploaded the addon, it should look something like this.

![hCaptcha Install Page BF](https://jpn-software.com/assets/github/hcaptcha/7.png)

Click the install button, wait a little and the install form should pop-up right in front of you. Fill the fields according to these steps:

1. Login into your **hCaptcha** account, or [register](https://hcaptcha.com/?r=6afb3f0980d0) if you don't have one.
2. Press on