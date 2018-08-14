## Formatting / code style
Follow the GoLang fmt for formatting.

## Commenting
Comments aren't used unless the purpose of a function isn't obvious at first sight. If the function is complex, consider simplifying it before writing a comment above what it does. Focus on writing readable code rather than having 100% comments. However for REST endpoints and data structures, this differs (see below).

### REST endpoints
Each endpoints must have:
1. description from the api docs
2. full path
3. rate limiter listed
4. link to discord docs 
5. date reviewed / created / modified
6. optional comment
<blockquote class="imgur-embed-pub" lang="en" data-id="a/Hxfyn2r"><a href="//imgur.com/Hxfyn2r"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

### Discord data structures
Each data structure must have:
1. link to discord docs 
2. date reviewed / created / modified
3. optional description (rarely needed)
4. optional comment (rarely needed)

# Branching model
This repository will branch of major versions, and possibly minor version (when it gets to that). Semantic versioning is used, meaning any version with the same major number, regardless of patch and minor version is backwards compatible (obviously there will be more functionality in v1.1, than v1.0).

# Pull requests / code contributions
Every contribution, except the wiki pages, require pull requests. If you do submit new content you must provide unit tests and benchmarks if possible. Unit tests helps the behavior to stay consistent on updates, and benchmarks will tell which solutions functions better (in most cases).

Also if you do provide new functionality, give a statement why it should be added. 

# Testing against the Discord API
There isn't a official script for this. Especially since I don't want to avoid spamming the Discord API. I suggest writing a small script to test your contribution specifically. I am interesting in automating pull requests by auto generating a bot with the PR content and automatically create a discord channel to verify changes / reliability of the PR (or something, seriously open for suggestions here).

# Asking for help
When not writing an issue that contributes to this library, add the prefix [help] in your title. Failure to do so will make your issue considered a low priority as you don't read the documentation.
