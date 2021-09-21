Welcome to the VidSnap wiki!
# Google policy violations :
***
 VidSnap violates 3 policies of Google Play Store

1. No app shouldn't use `android.permission.MANAGE_EXTERNAL_STORAGE` unless it is mandatory. But VidSnap uses for the WhatsApp Status Saver feature. Refer [here](https://support.google.com/googleplay/android-developer/answer/10467955#zippy=%2Cpermitted-uses-of-the-all-files-access-permission) for more info

2. App shouldn't download any executables within itself. VidSnap downloads `.so` files required by [FFmpeg-kit](https://github.com/tanersener/ffmpeg-kit/tree/main/android) to merge audio and video for [YouTube.java](https://github.com/Udhayarajan/VidSnap/blob/4b3ee5c163f6a0537b5e6a7a4f49c6be10dfe852/app/src/main/java/com/mugames/vidsnap/extractor/YouTube.java#L38) and for [FaceBook.java](https://github.com/Udhayarajan/VidSnap/blob/4b3ee5c163f6a0537b5e6a7a4f49c6be10dfe852/app/src/main/java/com/mugames/vidsnap/extractor/Facebook.java#L41)
even for Broadcast videos of [Twitter.java](https://github.com/Udhayarajan/VidSnap/blob/master/app/src/main/java/com/mugames/vidsnap/extractor/Twitter.java). To reduce APK size this dynamic loading was implemented

3. YouTube videos should not be downloaded by any APK. But it a main feature of VidSnap