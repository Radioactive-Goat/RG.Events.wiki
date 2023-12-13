There are multiple ways to install the package, the recommended one is by using the git URL.

## Method 1: Using git URL and UPM (Recommended)
- Copy the git URL for this repository from the repository home page
![image](https://github.com/Radioactive-Goat/RG.Events/assets/30323968/05b8f16e-2fef-45c5-b51b-d3165a05e597)
- In your unity editor navigate to Window > Package Manager.
- Click on the "+" icon on the top left corner, select "_Add package from Git URL..._" and paste the link copied in step one and hit enter.
![image](https://github.com/Radioactive-Goat/RG.Events/assets/30323968/3cd50084-b932-488c-b18d-cd2059d49f1c)
- That's it. You're good to go!

---

## Method 2: Using git submodules
- Copy the git URL as shown in the first method. Alternatively, you can fork this project and use the git URL of that repository.
- Go to your root directory and open your preferred terminal
- Replace the repository URL in this command and run 
```bash
git submodule add <repository_url> Packages/com.radioactivegoat.events
```
- Git submodules can be tricky to work with so don't use this method unless you know what you are doing.

---

## Method 3: Using the packages in release section of GitHub
You can also use the unity package files provided in the releases section of this repository but it may not be maintained and may not have the latest version of package uploaded.