# Introduction
## What is Omnicore?

Omnicore allows AndroidAPS to be used with the original Omnipod ('Eros' pods and not currently Omnipod Dash). The Omnicore app runs on an Android device, alongside a [special version](https://github.com/winemug/AndroidAPS) of AndroidAPS. The only hardware required is a RileyLink. (No Raspberry Pi is needed... Omnicore is not to be confused with [Omnipy](https://github.com/winemug/omnipy/wiki) which came first).

Currently (since 6 July 2019, and still the position at 22 November 2019) Omnicore is in alpha testing. Please note that it contains various bugs (including issues with reliably recording temporary basal rates in aaps; UI issues; plus connectivity issues). It cannot therefore be considered ‘released’ although it has over 100 daily users. Work on a followup beta release is underway. Please join the [slack channel](https://join.slack.com/t/omnicore-pdm/shared_invite/enQtODM0MzAxMDkzNzI5LWQ5MjEwNWNhOGNlZDI1YTcxNDhmYmNjNDE3YTU2MWY3OGNkMzZlMTc5MTFhYmI5MDBjNTk5YmQ1NGRhZGNlZDM) (omnicore channel) (nb this is a revised link 22/11/19), or see [Baris’ blog](https://balya.net/omnicore/) for updates. It is your decision to test it as you see fit, it is also your responsibility to ensure that it's working as you intended it to.

## Will it work with my phone?

Check the [phones compatibility list](https://docs.google.com/spreadsheets/d/1kQjleNXQr5TZb8dm9M87u33fBISIz4IJ8e55x9k-Rgs/edit?usp=drivesdk).

## Disclaimer And Warning

**By using this software, you agree to do so at your own risk and absolve the author(s) from liability for any kind of damage resulting from the use of it.**

If you want to install and use this software, please pay **close attention** to the following:

- Any new features are tested by a limited audience and for short term use. Something new may seem working at first, but then it may not and it may bring down everything.
- Installations are not supposed to be backwards compatible, so you may lose information when switching from a alpha/beta release to another one (either beta or a public release). You will e.g. need to reconfigure the application and lose the historical information.
- Some features may be present but inaccessible due to them being not fully functional.
- You must check for updates regularly for new releases and upgrade as soon as possible

## Omnicore wiki pages 

[Omnicore and AAPS setup](https://github.com/winemug/omnicore/wiki/Omnicore-and-AAPS-setup) – explains prerequisites, how to setup the Omnicore app, how to compile and setup AAPS and edit the code to overcome bugs affecting the basal rates.

[Omnicore use and troubleshooting](https://github.com/winemug/omnicore/wiki/Omnicore-use-and-troubleshooting) – explains how to start a pod with Omnicore, and describes some common troubleshooting.

[Omnicore DIY hardware](https://github.com/winemug/omnicore/wiki/Omnicore-DIY-hardware) – a ‘standard’ 433Mhz RileyLink in its default case is all that is needed to use Omnicore. This page describes other options, including fitting the RileyLink in a phone case (less to carry/charge), custom antenna design (to boost the range and reduce pod screamers), and wireless RileyLink charging.


