1. Register/Login to GitHub.com. Open your Token Settings - https://github.com/settings/tokens
2. Generate New Token > Generate New Token (Classic). Type in a Note, check read:packages. Set Expiration: no expiration. Click Generate Token button. Copy your new token. Don't lose it.
3. In Visual Studio go to Tools > Options > NuGet Package Manager > Package Sources. Click the green + button.
4. Click on the new package source that's made, change name: github-erfg12 and source: https://nuget.pkg.github.com/erfg12/index.json,
5. You'll get a username password prompt. Put in your GitHub username and your token as the password. Check the Remember box. Click OK.
6. When opening the NuGet package manager, you can switch from nuget.org to github-erfg12 and you'll see Memory.dll

<img src="https://github.com/user-attachments/assets/be51093f-f82f-4bae-bf95-cb90396f4705" />

<img src="https://github.com/user-attachments/assets/bec7027b-48e8-4d9b-9c67-31db4e8888ab" />
