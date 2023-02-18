**Issue**: _Can't execute jar- file: "no main manifest attribute"_ .  [Nice article on how to resolve this](https://www.baeldung.com/spring-boot-fix-the-no-main-manifest-attribute)

---

**Issue**: _Couldn't start docker on Ubuntu-WSL_.

![ubuntu-issue-starting-docker](https://user-images.githubusercontent.com/78896340/219851652-1cd8c631-48c9-4f36-aa5c-30a1b6a92231.png)

**Fix**:
1. Run `wsl.exe -l -v` to list what is running and on what version of wsl




![wsl-list-running-instances](https://user-images.githubusercontent.com/78896340/219851688-27fca6cf-743a-459d-9514-fbccef9a3faa.png)


2. Run `wsl.exe --set-version Ubuntu-22.04 2` where `Ubuntu-22-04` is the distribution name. Had to try several combinations of the name to get it right. Important thing is the distribution name must be without quotes and dashes instead of spaces. Could be different depending on how Ubuntu was installed. In this case it was installed from Microsoft App Store.

![wsl-ubuntu-switch-to-wsl2](https://user-images.githubusercontent.com/78896340/219851424-c81a9abb-e5bc-409a-8a09-2265e5bd227c.png)


![WindowsTerminal_616vFWJmj6](https://user-images.githubusercontent.com/78896340/219851777-98fe8188-f2bc-42b6-b04c-48d30ba65848.png)


---
