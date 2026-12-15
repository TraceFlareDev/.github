<p align="center">
  <img src="https://raw.githubusercontent.com/IsolateScope/flutter-devtools-rs/master/assets/icon/linux/fdt-128.png" width="96" height="96" alt="fdt icon">
</p>

<h1 align="center">IsolateScope</h1>

<p align="center">
  Open-source, native developer tools for Flutter and Dart, built in Rust.<br>
  Inspect, debug, and profile your applications with speed and precision.
</p>

---

## Why we exist

Flutter DevTools runs in a browser tab, and on big timelines it lags, loses network logs, and
leaves you to work out for yourself why a frame janked. We are building native desktop tools that
stay smooth with a million log lines and answer the question directly.

## Projects

### [fdt](https://github.com/IsolateScope/flutter-devtools-rs)

A fast, native Flutter DevTools for macOS, Windows and Linux. It connects to your running Flutter
app and puts everything on one time axis: frames, requests, logs, route changes and garbage
collections.

- **Logs** and **Network** that search and filter a million records while the app keeps running
- **Performance** with a one-sentence reason for every slow frame, CPU profiles and widget rebuild counts
- **Memory** with live heap charts and heap snapshots analysed for leaks
- **Timeline** that ties all of it together, so one click jumps to the same moment in every tool

Written in Rust with [GPUI](https://github.com/zed-industries/zed), the UI framework behind the Zed editor.

**Status:** early development. There are no prebuilt downloads yet, so build it from source
(see the [README](https://github.com/IsolateScope/flutter-devtools-rs#install)). The widget
inspector, saved sessions and signed installers are still to come.

## Get involved

- **Try it** and tell us where it falls short: [open an issue](https://github.com/IsolateScope/flutter-devtools-rs/issues/new/choose)
- **Contribute** code, ideas or bug reports: start with [CONTRIBUTING.md](https://github.com/IsolateScope/flutter-devtools-rs/blob/master/CONTRIBUTING.md)
- **Report a security problem** privately through the [security policy](https://github.com/IsolateScope/flutter-devtools-rs/security/policy)
- **Support the project** on [Ko-fi](https://ko-fi.com/nikakirkitadze): sponsorship pays for a Windows code-signing certificate, test devices and CI time, and maintenance

Everyone taking part follows our [Code of Conduct](https://github.com/IsolateScope/flutter-devtools-rs/blob/master/CODE_OF_CONDUCT.md).

---

<sub>IsolateScope is an independent organisation. It is not affiliated with or endorsed by Google or the
Flutter team. Flutter and the related logo are trademarks of Google LLC.</sub>
