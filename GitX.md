[GitX](https://github.com/gitx/gitx)

### Install Instructions
1. Clone repo:
```
git clone --recursive https://github.com/gitx/gitx.git
```
2. Open xcode project:
```
open gitx/GitX.xcodeproj
```
3. Set build location:
    1. Go to File -> Project settings.
    2. Click the 'Advanced' button.
    3. Select 'Custom' and select 'Relative to Workspace' in the pull down.
    4. Click done, done.
4. Build the app:
    1. Product -> Build.
5. Place app in the Applications directory:
```
mv gitx/Build/Products/Debug/GitX.app ~/Applications
```