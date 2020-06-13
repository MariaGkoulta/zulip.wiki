# Frontend Issues

Zulip's frontend is mainly implemented in JavaScript, TypeScript, HMTL (powered by Jinja2 and Handlebars) and it also uses the front-end web server nginx, which serves all the Zulip traffic.

Concerning the frontend part of Zulip, we have contributed to two minor issues: 
* [Link for help near the setting of link previews](#helpLink)
* [Enhancement of "X" visibility in a dialog box](#xvisibility)

## <a name="helpLink"></a>Link for help near the setting of link previews 
Due to the confusion that a setting caused to the users, the need of a help icon that would lead to the respective documentation was desirable. Specifically, it was considered possible that some users would not understand the result of enabling the setting of link previews, and therefore an additional explanation would be really helpful. 

The related issue can be found [here](https://github.com/zulip/zulip/issues/13450).
The implementation of this issue can be found in this [branch](https://github.com/MariaGkoulta/zulip/tree/help-button-near-link-previews) and the respective pull request is [14444](https://github.com/zulip/zulip/pull/14444).

## <a name="xvisibility"></a>Enhancement of "X" visibility 
The second [issue](https://github.com/zulip/zulip/issues/14459) that we worked on concerns the enhancement of the visibility of the close button "X" in the dialog box that pops up in case of the user not having anything to send.
This issue arises when the user has night mode enabled.
For this purpose, we made use of [this](https://webaim.org/resources/contrastchecker/) tool in order to check the contrast of the colors and get better results.

The related issue can be found [here](https://github.com/zulip/zulip/issues/14459).
The implementation of this issue can be found in this [branch](https://github.com/MariaGkoulta/zulip/tree/x-visibility-enhancement) and the respective pull request is [14480](https://github.com/zulip/zulip/pull/14480).
