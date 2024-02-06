TweakScaleRescaled is in the final testing stages before being added to CKAN.  If you'd like to try it early, you can follow these steps:

1. In CKAN, go to Settings -> CKAN Settings:

![image](https://github.com/JonnyOThan/TweakScale/assets/9804078/99ea3a49-07de-4e48-810e-16206348fb71)

2. In the settings window, click the "new" button under the metadata repositories:

![image](https://github.com/JonnyOThan/TweakScale/assets/9804078/d6ae1d84-8f97-41c1-a358-c0d3cf5ea32a)

3. Enter a name (this doesn't matter), `https://github.com/JonnyOThan/TweakScale/raw/master/Docs/CKAN.zip` in the URL field, then click Add:

![image](https://github.com/JonnyOThan/TweakScale/assets/9804078/d3154d4f-9aa4-4dfa-a39b-b43bd669cfc1)

4. Close the Settings window

You should now be able to install TweakScaleRescaled with CKAN, with full dependency and conflict metadata.

Note that at some point, TweakScaleRescaled will be officially added to CKAN and the zip file above will be deleted.  When this happens, CKAN will tell you that it failed to download the repository metadata from that link.  Just tell it to skip the file, and it will remove it from your settings.
