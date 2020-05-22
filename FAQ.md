# Behavior of Module.git-version

If your project is using ZMK and GitHub actions you may notice that the `Module.git-version` module cannot compute the version of the project snapshot. This is because, by default, github does not contain information about project history or tags you have crated.

To address this you need to [modify your workflow to fetch tags](https://github.com/actions/checkout#fetch-all-tags). At the time of this writing the advice is to include those two steps:

```
- uses: actions/checkout@v2
- run: git fetch --depth=1 origin +refs/tags/*:refs/tags/*
- run: git fetch --prune --unshallow --tags
```