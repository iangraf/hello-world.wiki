# Windows Developer Setup Instructions

## Chocolatey
From admin PowerShell
```
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```
### Packages
#### Recommended
From admin PowerShell
```
choco install vscode -y
choco install git.install -y
choco install nodejs.install -y
choco install yarn -y
choco install docker-for-windows -y
choco install googlechrome -y
choco install firefox -y
choco install slack -y
choco install 7zip.install -y
choco install beyondcompare -y
```
#### Optional
```
choco install openoffice -y
choco install citrix-receiver -y
choco install sourcetree -y
choco install fiddler -y
choco install curl -y
```

## Global NPM Packages
```
npm install -g @vue/cli
npm install -g serve
```

## Configure Git for Windows (https://services.github.com/on-demand/windows/configure-git)

### Defining user.name
Enter `git config --global user.name "your name"` in your Command Line Interface; where `your name` is the name you want to attribute to the commits you make.

### Defining user.email
In your terminal application enter, `git config --global user.email your_email@email_host.com`; where `your_email@mail_host.com` is the e-mail address associated with your GitHub account.

### Configure Line Endings
1. Open your terminal application.
2. Enter: `git config --global core.autocrlf true`.
3. To ensure you applied the configuration setting, you can enter: `git config --global --list` to view the different configurations settings.

### Store Your Password
1. Enter, `git config --global credential.helper wincred`
2. Perform an operation that normally requires you to enter your password, like `git push`. Then, enter your password when prompted, and you shouldn’t have to enter it again.

## VS Code extensions
- Vue.js Extension Pack

## Chrome plugins
- Vue.js devtools
- Octotree
- Postman
