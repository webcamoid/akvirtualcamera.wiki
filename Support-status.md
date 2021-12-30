If some application is missing, or it's status is wrong, consider doing your own test and [informing the results in the issues page](https://github.com/webcamoid/akvirtualcamera/issues). Apps needing an account to work, won't be tested, and won't receive any official support.

# Mac

Since akvirtualcamera is distributed with it's binaries unsigned, it may not work in some programs, you can try [signing](https://developer.apple.com/developer-id/) akvirtualcamera, [notarizing](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution) it, or applying some [hack](https://github.com/webcamoid/akvirtualcamera/wiki/Hacks) to make it works in those programs.

:green_heart: Works  
:yellow_heart: Maybe works  
:heart: Does not works

<table>
    <thead>
        <tr><th>Program</th><th>Works?</th><th>Notes</th></tr>
    </thead>
    <tbody>
        <tr><td>CamTwist</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Firefox Adobe Flash Player</td><td>:heart:</td><td></td></tr>
        <tr><td>Firefox HTML5</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Google Chrome Adobe Flash Player</td><td>:heart:</td><td>Flash not working</td></tr>
        <tr><td>Google Chrome HTML5</td><td>:green_heart:</td><td></td></tr>
        <tr><td>ManyCam</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Opera HTML5</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Photo Booth</td><td>:green_heart:</td><td>You must either sign virtual camera binaries, or disable the System Integrity Protection (SIP)</td></tr>
        <tr><td>Safari</td><td>:heart:</td><td>Nothing works</td></tr>
        <tr><td>Skype</td><td>:yellow_heart:</td><td>Untested, needs account</td></tr>
        <tr><td>Zoom.us</td><td>:green_heart:</td><td>Test call working fine</td></tr>
    </tbody>
    <tfoot>
        <tr><th>Program</th><th>Works?</th><th>Notes</th></tr>
    </tfoot>
</table>

# Windows

The virtual camera is a DirectShow filter and doesn't works in UWP and Media Foundation based apps.

:green_heart: Works  
:heart: Does not works

<table>
    <thead>
        <tr><th>Program</th><th>Works?</th><th>Notes</th></tr>
    </thead>
    <tbody>
        <tr><td>AlterCam</td><td>:green_heart:</td><td></td></tr>
        <tr><td>AMCap</td><td>:heart:</td><td></td></tr>
        <tr><td>aMSN</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Bandicam</td><td>:green_heart:</td><td></td></tr>
        <tr><td>CyberLink PerfectCam</td><td>:green_heart:</td><td></td></tr>
        <tr><td>CyberLink YouCam</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Firefox Adobe Flash Player</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Firefox HTML5</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Free2X Webcam Recorder</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Google Chrome Adobe Flash Player</td><td>:heart:</td><td>Not detecting any webcam in general</td></tr>
        <tr><td>Google Chrome HTML5</td><td>:green_heart:</td><td></td></tr>
        <tr><td>GraphEdit</td><td>:green_heart:</td><td></td></tr>
        <tr><td>GraphStudioNext</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Internet Explorer</td><td>:heart:</td><td></td></tr>
        <tr><td>iSpy</td><td>:green_heart:</td><td></td></tr>
        <tr><td>ManyCam</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Microsoft Edge</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Open Broadcaster Software (OBS)</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Opera HTML5</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Pidgin</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Skype for Desktop</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Skype UWP</td><td>:heart:</td><td>UWP apps does not supports DirectShow filters</td></tr>
        <tr><td>SparkoCam</td><td>:green_heart:</td><td></td></tr>
        <tr><td>SplitCam</td><td>:heart:</td><td>Crash</td></tr>
        <tr><td>VirtualBox</td><td>:heart:</td><td>Can detect the camera, but on guest it show a blue frame with some predefined formats.</td></tr>
        <tr><td>VLC</td><td>:green_heart:</td><td></td></tr>
        <tr><td>WebCam2000</td><td>:heart:</td><td></td></tr>
        <tr><td>WebcamMax</td><td>:green_heart:</td><td></td></tr>
        <tr><td>WebcamViewer</td><td>:green_heart:</td><td></td></tr>
        <tr><td>webcamXP</td><td>:heart:</td><td></td></tr>
        <tr><td>Yawcam</td><td>:heart:</td><td>Crash</td></tr>
        <tr><td>Zoom.us</td><td>:green_heart:</td><td>Test call working fine</td></tr>
    </tbody>
    <tfoot>
        <tr><th>Program</th><th>Works?</th><th>Notes</th></tr>
    </tfoot>
</table>
