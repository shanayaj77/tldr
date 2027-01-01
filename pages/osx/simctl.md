# simctl

> Manage iOS simulators and their apps from the command line.
> See also: `xcrun`.
> More information: <https://developer.apple.com/documentation/xcode/running-your-app-in-simulator-or-on-a-device>.

- List all available simulators:

`xcrun simctl list devices available`

- List installed runtimes:

`xcrun simctl list runtimes`

- Boot a simulator:

`xcrun simctl boot {{device_udid}}`

- Wait until a simulator has finished booting:

`xcrun simctl bootstatus {{device_udid}} -b`

- Install an app on the booted simulator:

`xcrun simctl install booted {{path/to/app.app}}`

- Launch an app on the booted simulator:

`xcrun simctl launch booted {{bundle_id}}`

- Take a screenshot of the booted simulator:

`xcrun simctl io booted screenshot {{path/to/screenshot.png}}`

- Shut down a simulator:

`xcrun simctl shutdown {{device_udid}}`
