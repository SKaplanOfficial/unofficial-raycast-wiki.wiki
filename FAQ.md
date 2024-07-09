Also see the [FAQ section of the Raycast manual](https://manual.raycast.com/#:~:text=FAQ) and Raycast's [general FAQ](https://www.raycast.com/faq).

## General FAQ

### Q: Where do I submit feature requests or bug reports?

For feedback on Raycast in general, start by checking in the [#bugs](https://raycastcommunity.slack.com/archives/C01A0R0NXGQ) and [#suggestions](https://raycastcommunity.slack.com/archives/C01AC2X0GMN) channels of the official Slack community to see if your issue or request has already been reported. If someone's already reported it, you can react to their message to show your support. If not, you can create a new message in the appropriate channel.

You can also submit feedback directly to the Raycast team using the [Send Feedback](raycast://extensions/raycast/raycast/send-feedbackk) command within Raycast.

For feedback on specific extensions, you can submit an issue on the [Raycast Extensions GitHub repository](https://github.com/raycast/extensions/issues/new/choose) using the [Extension Bug Report](https://github.com/raycast/extensions/issues/new?assignees=&labels=extension%2Cbug&projects=&template=extension_bug_report.yml&title=%5BExtension+Name%5D+...) or [Extension Feature Request](https://github.com/raycast/extensions/issues/new?assignees=&labels=extension%2Cfeature+request&projects=&template=extension_feature_request.yml&title=%5BExtension+Name%5D+...) templates. Alternatively, you can use the `Command+K` menu from Raycast's main search window to Report a Bug (`option+command+B`) or Request a Feature (`option+command+F`).

For feedback related to the Raycast API, developer tools, or documentation, submit an issue on the [Raycast Extensions GitHub repository](https://github.com/raycast/extensions/issues/new/choose) using the appropriate template. You can also ask questions in the [#extensions](https://raycastcommunity.slack.com/archives/C02HEMAF2SJ) channel of the official Slack community.

## Extensions FAQ

### Extension Development FAQ

#### Q: How do I get data from an application into Raycast?

It depends on the application and the data you want to access. Here are a few common methods:

**For applications that support scripting with AppleScript**: You can use the [runAppleScript](https://developers.raycast.com/utilities/functions/runapplescript) function provided by [@raycast/utils](https://www.npmjs.com/package/@raycast/utils) to run AppleScript code and get the result. The data available via AppleScript varies significantly by application.

**For applications that store data locally**: You can read the data directly from the application's data files. This may require reverse-engineering the file format or using a library that can read the file format. Be sure to respect the application's terms of service when accessing data this way, and make sure you have the user's permission to access the data.

**For applications that provide an API**: You can use the [useFetch](https://developers.raycast.com/utilities/react-hooks/usefetch) hook provided by [@raycast/utils](https://www.npmjs.com/package/@raycast/utils) to make HTTP requests to the application's API. You may need to authenticate with the API using an API key.

#### Q: How do I store data for my extension?

There are several ways, each with pros and cons depending on your use case:

- [Raycast's Cache API](https://developers.raycast.com/api-reference/cache) - For small amounts of data (<10MB) or cases where losing least recently accessed data is acceptable (Unencrypted)
- [Raycast's LocalStorage API](https://developers.raycast.com/api-reference/storage) - For small-medium amounts of data (<100MB), data that requires built-in encryption
- [Node.js's file read/write APIs](https://nodejs.org/en/learn/manipulating-files/writing-files-with-nodejs) - For large amounts of data, data you want to control the storage format of, or data for which you wish to implement a custom encryption strategy

If manually writing files to the disk, you can store them the extensions support directory accessed via [environment.supportPath](https://developers.raycast.com/api-reference/environment#environment). Alternatively, if needed, you can read/write files in directories that users grant Raycast permission to access.

## QuickLinks FAQ

## Script Commands FAQ

### Q: Where can I find script commands others have made?

You can find script commands organized by category in the official [Script Commands Repository](https://github.com/raycast/script-commands/tree/master/commands#raycast-script-commands). To install commands from there, download the desired script files and [move them to your Scripts directory](https://github.com/raycast/script-commands/tree/master?tab=readme-ov-file#install-script-commands-from-this-repository).

You can also find and install script commands using the unofficial [Script Commands Store](https://www.raycast.com/tholanda/script-commands) extension by [Thiago Holanda](https://www.raycast.com/tholanda).

### Q: Do script commands sync with Cloud Sync for Raycast Pro?

No.
