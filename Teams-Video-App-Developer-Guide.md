**Summary:**
- Solution is platform agnostic. It would be identical experience across platform, eg. Windows, macOS.

**Teams JS client SDK API help doc**
[Link](https://microsoftapc.sharepoint.com/:w:/t/SOXTeams/ERWo83UiscdIsTw1HGgFsdwBgKhRXWaYzimxJHOggedVAQ?e=GwXQOE)

**Teams JS Client SDK for video exensibility**
[link](https://github.com/OfficeDev/microsoft-teams-library-js/blob/master/src/public/video.ts)


**Video formats limitation**
- Format: Only NV12 is supported. RGB(A) is not supported. Sample app has provided sample code for video format conversion between NV12 and RGB(A) .

**Sample app**
- 
- github Link: https://github.com/wcpeter1988/Teams-VideoApp-example/tree/master/app/wasm_files



**Test app**
- This test app simulates Teams client meeting environment with video extensibility enabled.
- Download for video extensibility: https://microsoftapc-my.sharepoint.com/:u:/g/personal/zhouminliang_microsoft_com/Ef2APBTPa1JIpS6HPYhkOCsBauqA-0vZXsQbhLaaKwQRTA?e=cF3LAW
- How to use: refer to **README.md** inside of the folder.


**Video app implementation guidance**
- Video frame related data, including any raw video frame and any data calculated from video frame, must only be consumed in user's local computer, and should not be uploaded to the network.
- The JavaScript in video app must only operate on the latest videoFrame. Using references to previous video frames can result in unexpected behavior.
- Video frame size can change any time, so size sensitive resources for processing video frames should be recreated when video frame size changes.
- Call `microsoftTeams.video.registerForVideoEffects()` as early as possible. Call `microsoftTeams.video.registerForVideoFrame()` after required resources downloaded and the video app initialization is finished.
- Ensure the stability of effect algorithm. When calling `notifyFrameProcessed()`, ensure video frame has been fully processed even if the algorithm crashes. When using a video app, users will surprise for any video frame without effect applied.
- Video app should compliant to Teams client SDK terms of use: https://docs.microsoft.com/en-us/legal/microsoft-apis/terms-of-use.

**Performance expectation**

- Video frame processing time:
  - Less than 30 milliseconds in preview version.
  - Less than 20 milliseconds in formal/GCC version.
- Video app loading time:
  - Less than 4 seconds in preview version.
  - Less than 2 seconds in formal/GCC version.
- App Size < 20MB
- Memory < 150MB
- Latency < 100ms

**Manifest schema**
- Reference: <A  href="https://docs.microsoft.com/en-us/microsoftteams/platform/resources/schema/manifest-schema#developer">Manifest schema reference - Teams | Microsoft Docs</A>
- Required schema examples

```
{
  "$schema": "https://developer.microsoft.com/en-us/json-schemas/teams/v1.7/MicrosoftTeams.schema.json",
  "manifestVersion": "devPreview", // Required for meetingExtensionDefinition for sideloading. Will have a published version 1.10
  "id": "e58bac8e-94ff-4dce-8892-9bcd564fb36c", // Guid
  "version": "1.0.0",
  "packageName": "com.microsoft.teams.videopp",
  "developer": {
    "name": "Microsoft",
    "websiteUrl": "https://videoapp.microsoft.com",
    "privacyUrl": "https://videoapp.microsoft.com/privacy",
    "termsOfUseUrl": "https://videoapp.microsoft.com/terms"
  },
  "name": {
    "short": "Teams VideoApp example",
    "full": "Teams VideoApp example (Preview)"
  },
  "description": {
    "short": "A short description for the video app",
    "full": "A full description for the video app"
  },
  "icons": {
    "outline": "outline.png", // A relative path to a transparent .png icon — 32px X 32px
    "color": "color.png" // A relative path to a full color .png icon — 192px X 192px
  },
  "accentColor": "#1da2b4",
  "permissions": [ "identity", "messageTeamMembers" ],
  "devicePermissions": [
    "media"
  ],
  "authorization": { // RSC permission section for gating teams client sdk video api.
    "permissions": {
      "resourceSpecific": [
        {
          "name": "CameraStream.Read.User", // gating api: registerForVideoFrame
          "type": "Delegated"
        },
        {
          "name": "OutgoingVideoStream.Write.User", // gating api: registerForVideoFrame
          "type": "Delegated"
        }
      ]
    }
  },
  "validDomains": [ "videoapp.microsoft.com" ], // Domain for video app url
  "meetingExtensionDefinition": {
    "filters": [ // for showing filters inside of video effects quick picker section.
      {
        "id": "310a65de-24ce-445e-9e1e-dd4ef0f0114b", // Guid
        "name": "FilterA",
        "thumbnail": "PreviewEffect.png" // A relative path to the filter thumbnail.png
      }
    ],
    // Video app web page url for both processing video frames and ustomization experience. The domain should be one of **validDomain**。
    "videoAppContentUrl": "https://videoapp.microsoft.com/Teams-VideoApp-example/app/configure.html" 
  }
}
```
- Validate app manifest: https://dev.teams.microsoft.com/appvalidation.html

**Video app manifest requirements**

- Each A/V Filter must have non-empty guid, and the Id value must be unique among all filters in the MeetingExtensionDefinition.
- The number of A/V filters can't exceed **16** (for now).
- Each A/V filter thumbnail image file size can't exceed **2MB**.
- Filter's VideoAppContentUrl can not be empty.
- Thumbnail image file resolution matching **74 x 42** viewport. abs(width / height - 74 / 42) < 0.01
- Value of each filter's thumbnail must be a valid path to a file in the PNG format as **24-bit RGB** or **32-bit RGBA**.
- RawFormat: PNG
- PixelFormat: Format24bppRgb or Format32bppArgb

Manifest updates - when app developers intends to modify apps, scenarios for example as follows:
- Add new filters
- Remove previous filters
- Update icons for existing filters



**Video App submission and Update process During Trial**
- Test your changes on a test site instead of making any changes on production server without notice of MS team.
- Notify MS team to validate your changes on the test site with the manifest file if there're Manifest file changes.
- Update your production server after the changes are validated and confirmed from MS team.
- No matter you update the Manifest or only update the webservice for the algorithm, pls notify MS team to validate the app as first step.


**Video app deployment suggestions**

- Deploy the static resources to reliable CDN to ensure the availability and network bandwidth in different regions. 
- Apply cache and version strategy to the static resources to ensure the resources can be cached in users' computers without further downloading until the resources are changed.

**Other reference**

- App developer can access the Teams UI tool kit here https://www.figma.com/file/V8A7DlLM3NyBrxuKHtiXmU/Microsoft-Teams-UI-Kit-(Community)?node-id=6150%3A141
- App developer can access the telemetry sdk here
https://1dsdocs.azurewebsites.net/getting-started/javascript-getting_started.html
- App developers can access a list of information via context api from teams client sdk after their app is loaded.https://docs.microsoft.com/en-us/javascript/api/@microsoft/teams-js/context?view=msteams-client-js-latest#hostClientType
- App developers can also append the field to the url to get the value from sdk before app is loaded. 
eg. url/?hostClientType={hostClientType} and run time we fill value which can be use by app developer to take appropriate actions from their end.