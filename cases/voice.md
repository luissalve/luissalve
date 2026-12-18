[Luis Monsalve](https://github.com/luissalve) · [Engineering case studies](../README.md#engineering-case-studies) · [Leer en español](https://lmonsalveservices.com/es/#voice)

<img src="../assets/cases/voice.webp" width="100%" alt="Voice Handoffs">

# Voice Handoffs

A voice agent can tell a caller the transfer is underway before the phone system completes the action. Reading the transcript alone can hide that gap.

## Checking the transfer

I compared what the agent said with the results returned by its tools. I protected the transfer step from interruptions and added a regression test for that setting.

## How I checked it

I reviewed **over 1,000 transcribed calls**. About **1 in 100** contained at least one interrupted tool action.

The review included several tools. The count covers calls with any interrupted action. It cannot establish a failed-transfer rate or measure the effect of the change.

[See how I checked the handoff on LMonsalve Services](https://lmonsalveservices.com/#voice) · [Versión en español](https://lmonsalveservices.com/es/#voice)
