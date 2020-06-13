During our contribution we had the chance to familiriaze ourselves with Zulip's structure by adding a new feature. Particularly, this issue, which is presented below, gave us the opportunity to work both on backend and frontend. 
Zulip's backend has a well-structured architecture, as it makes use of Django Web Framework for its development and implementation and the Tornado web app server for the real time push-system that supports. By contributing on this issue we acquired valuable knowledge concerning new aspects of web app development.

This new feature concerns the adjustability of Zulip's theme to the user's browser color theme. Namely, when user's browser is on night mode, Zulip's theme will automatically be set to night mode, as well. In case that the user changes the bowser's theme into day mode, Zulip's theme will be adjusted to day mode, too.
In order to provide the above setting, after discussion with the development team, we made two different implementations. Specifically:
* [Automatic theme detection with two seperate checkboxes](#twoCheckboxes)
* [Automatic theme detection with dropdown list](#dropdownList)

## <a name="twoCheckboxes"></a>Automatic theme detection with two seperate checkboxes

![](https://user-images.githubusercontent.com/43913366/81480283-524c3400-9231-11ea-950e-dad7c899edcc.gif)

The first implementation is created in such a way that it harmonizes with the already existing option (checkbox) of the night mode operation by adding another checkbox for the new feature and relating in to the previous one.

The related issue can be found [here](https://github.com/zulip/zulip/issues/14451).
The implementation of this issue can be found in this [branch](https://github.com/MariaGkoulta/zulip/tree/automatic-theme-detection) and the respective pull request is [14922](https://github.com/zulip/zulip/pull/14922).

## <a name="dropdownList"></a>Automatic theme detection with dropdown list

![](https://user-images.githubusercontent.com/43913366/82118905-cc753f00-9782-11ea-896e-25a22ad27f26.gif)

The second implementation was done by adding a dropdown list which integrates the existing night mode functionality along with the new automatic detection feature. The second version refers to the creation of a list with three options: Automatic, Night mode, Day mode.

The related issue can be found [here](https://github.com/zulip/zulip/issues/14451).
The implementation of this issue can be found in this [branch](https://github.com/MariaGkoulta/zulip/tree/night-mode-dropdown) and the respective pull request is [14997](https://github.com/zulip/zulip/pull/14997).

