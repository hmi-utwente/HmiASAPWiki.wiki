
## 1. Understand what voices you have available:
- Not all installed voices seem to be available to the SAPI. To check which are, we can look in the registry...
- Run regedit.exe and at the entries in `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Speech\Voices\Tokens` 
- For each voice, look at the attribute key, inside is a "Name" property, with a value like `Microsoft Zira` or `Microsoft Zira Desktop`
- To use this voice in ASAP, note this string down. Sometimes, even if the name is noted without the "Desktop" suffix, it seems to be necessary to add it regardless.
- (If you find there are voices missing, see the last section on how to make installed voices work regardless)

## 2. Configure to use Microsoft SAPI (speech api) in your agentspec (replace the existing ttsbinding and speechengine loaders):
- Note the "voicename" attribute in the speechengine loader.
```xml
<Loader id="ttsbinding" loader="asap.sapittsbinding.loader.SapiTTSBindingLoader">
</Loader>
<Loader id="speechengine" loader="asap.speechengine.loader.SpeechEngineLoader" requiredloaders="facelipsync,ttsbinding">
  <Voice factory="WAV_TTS" voicename="Microsoft Zira Desktop" />
</Loader>
```

## 3. Use the XML Speech Markup in BML to set the voice:
- Currently, whatever voice is set in the speechengine loader above is overridden when multiple agents are loaded.
- Until this is fixed, you can simply use the description extension to define the voice for each speech request...
- ...and as you can see below, that allows for some extra control through the XML markup (i.e. the <spell> tag to spell out words). More documentation on the [SAPI TTS XML markup can be found here](https://documentation.help/Microsoft-Speech-Platform-SDK-11/WP_XML_TTS_Tutorial.htm)
- Note that you can also use some less rigid requirements in the `<voice>` tag, (such as `Gender=Male`) instead of the exact voice name.

```xml
<bml id="bml0" ...>
  <speech id="s1" start="1">
    <text>Hello there. HMI rocks</text>
    <description priority="2" type="application/ssml+xml">
      <speak xmlns="http://www.w3.org/2001/10/synthesis">
        <voice required="Name=Microsoft Zira Desktop" />
          Hello there. <spell>HMI</spell> rocks.
      </speak>
    </description>
  </speech>
</bml>
```

## Add missing voices through registry:
- If an installed voice is missing from the registry key mentioned in 1. (but it shows up i.e. in the Windows TTS settings panel), you can manually add it.
- The keys for installed (but not SAPI enabled) voices can actually be found in another folder in the registry: `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Speech_OneCore\Voices\Tokens`
- To copy a key from there, just right-click on the voice token folder (i.e. "MSTTS_V110_enUS_MarkM") and select export to save it to a .reg file
- Open the .reg file with a text editor. There are two paths, in both paths, change the `..\Speech_OneCore\..` part to `..\Speech\..`. Save the file.
- Double click the .reg file to import it to the registry. The voice should have an entry now in the original folder, and be available to the Microsoft SAPI right away.

Also have a look at this guide in case you need more details, there seems to be some differences in their method to make voices available for 32bit and 64bit SAPI by adding an entry to WOW6432node: https://www.ghacks.net/2018/08/11/unlock-all-windows-10-tts-voices-system-wide-to-get-more-of-them/