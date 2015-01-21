Commit messages have to follow the following pattern, in order to be approved:

**_ [TAG] Message explaining what this commit has changed**

***

**_**

**_** can be replaced by **+**, **-** or \*.

A plus-sign **(+)** implies, that a feature or file(s) has/have been added with this commit.

A minus-sign **(-)** implies, that a feature or file(s) has/have  been removed.

An asterisk **(\*)** implies, that a feature or file(s) has/have been changed **and** is also used, when denoting, that a bug has been resolved with this commit.

***

**[TAG]**

**TAG** is replaced by what tool is affected by the message denoted in this line. Use the directories of the repository as reference. The tag is **always** in uppercase and inclosed in square brackets. If a tag is not unique by only using the parent directory (say: *extensions/abc* and *standalone/abc* exist, so **[ABC]** is ambiguous), append the previous folder name, until the tag is unique.

***

**Message explaining what this commit has changed**

Try to begin this using a verb (*i.e. changed/refreshed/eliminated/updated/added*) and explain every feature added/bug fixed in it's own line. Messages can only contain one sentence (and therefore: only one line).

***

Multiple messages can be combined, by connecting them with **ONE** line break, but try to make each commit as independent as possible. (Commit for every bug fixed/feature added, instead of commiting one big chunk of bugfixes/features.)

One commit is only allowed to change one tool at a time. If you're planning on pushing changes on different tools, please keep them apart using different commits and push those together afterwards.

**Don't** list the files changed in the commit-message, just to have a commit-message. Try to be as descriptive, but at the same time, as short as possible.

***

Examples:
>\+ [CHROME] Added logo-change when channel goes live

>\* [CHROME] Fixed bug not showing the schedule after switching a tab

>\+ [STANDALONE/OSX] Added apple-developer certificate