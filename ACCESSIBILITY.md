# Accessibility in XDR Display Duo

The aim is to control volume and mute with the keyboard and to expose
status as text in Terminal on macOS. The setup also uses System Settings
and Audio MIDI Setup, which are part of macOS.

## Current limitations and alternatives

Media keys, function-key settings and assistive shortcuts can overlap.
If a volume key is difficult to use, the documented `xdr-volume get`
command reports volume and mute as text. An average volume cannot tell
you whether both displays are audible. VoiceOver and keyboard layouts
have not been exhaustively tested.

## Report a barrier

[Open an issue](https://github.com/ressl/xdr-display-duo/issues/new?template=accessibility.yml)
or email [Robert Ressl](mailto:rr@ressl.ch) with the subject
`XDR Display Duo accessibility`. English and German are welcome.
Describe which task was difficult, where you got stuck and what would help.
Details about your environment or assistive technology are optional.
Please omit personal data and private material. No diagnosis or screenshot
is needed.

## Reviewing a change

Check text output without relying on sound or icons. For changes to the
helper, check keyboard access and document any macOS permission prompts.
Use hardware-free tests when physical displays are unavailable.
This guidance is not a claim of formal accessibility conformance.
