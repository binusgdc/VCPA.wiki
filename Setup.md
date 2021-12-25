## Project Setup

<a id="nixenv"></a>

### \*nix Environment

It is recommended to install `nvm` to ease Node version management:

```console
$ curl https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh > install.sh
$ chmod +x ./install.sh
$ ./install.sh
```

Refresh the terminal and verify the installation:

```console
$ command -v nvm
nvm
```

Install Node and verify it is at version v16.6.0 or higher:

```console
$ nvm install node
$ node --version
v17.3.0
```

Clone the repository and install the required packages:

```console
$ git clone https://github.com/binudgdc/VCPA.git
$ cd ./VCPA
$ npm install
$ npm install -g typescript
```

Create a `config.json` file to store secrets and IDs:

```console
$ touch config.json
```

```json
{
	"token": "", // Paste Discord bot token here
	"serviceLocationWhiteList": [ // This is a list of servers the bot will be in
		{
			"guildId": "", // Paste server ID here
			"ioChannelId": "", // Paste channel ID to be used to issue commands here
			"commandAccessRoleIds": [ // Choose role(s) that will be needed to use the bot
				"", // Paste role ID here
				// ...
			]
		},
		// Add more servers as desired
	]
}
```

Optionally, you may use a [JSON schema validator](https://www.jsonschemavalidator.net/s/A5vR81EE) to validate your
`config.json` file.

Finally, build and run the source:

```console
$ tsc
$ node build/index.js
```

## Windows Environment

It is highly recommended to [install WSL](https://docs.microsoft.com/en-us/wsl/install) and [use \*nix tools](#nixenv):

```console
PS> wsl --install
```

Otherwise, the following steps may be used instead:

[Download](https://nodejs.org/en/download/current/) and run the appropriate installer. **Ensure the version is v16.6.0
or higher**.
![wnode0](https://cdn.discordapp.com/attachments/874561618401443850/910055118311931934/unknown.png)

<details>
<summary>
Installation Procedure
</summary>

![wnode1](https://cdn.discordapp.com/attachments/874561618401443850/910055339364347925/unknown.png)
![wnode2](https://cdn.discordapp.com/attachments/874561618401443850/910055643182927912/unknown.png)
![wnode3](https://cdn.discordapp.com/attachments/874561618401443850/910055787353735188/unknown.png)
![wnode4](https://cdn.discordapp.com/attachments/874561618401443850/910055996108455956/unknown.png)
![wnode5](https://cdn.discordapp.com/attachments/874561618401443850/910056106154410024/unknown.png)
![wnode6](https://cdn.discordapp.com/attachments/874561618401443850/910056232298094642/unknown.png)

</details>

[Download and install Github Desktop](https://desktop.github.com), then clone the repository.

<details>
<summary>
Cloning Procedure
</summary>

![](https://cdn.discordapp.com/attachments/693734786052784158/910076479524724747/github1.jpg)
![](https://cdn.discordapp.com/attachments/693734786052784158/910076705895485440/github2.jpg)
![](https://cdn.discordapp.com/attachments/693734786052784158/910077150168764456/github3.jpg)

</details>

Open the repository root and install the required packages:

```console
PS> npm install
PS> npm install -g typescript
```

Open the repository root in Windows File Explorer and create a `config.json` file to store secrets and IDs:

```json
{
	"token": "", // Paste Discord bot token here
	"serviceLocationWhiteList": [ // This is a list of servers the bot will be in
		{
			"guildId": "", // Paste server ID here
			"ioChannelId": "", // Paste channel ID to be used to issue commands here
			"commandAccessRoleIds": [ // Choose role(s) that will be needed to use the bot
				"", // Paste role ID here
				// ...
			]
		},
		// Add more servers as desired
	]
}
```

Optionally, you may use a [JSON schema validator](https://www.jsonschemavalidator.net/s/A5vR81EE) to validate your
`config.json` file.

Finally, build and run the source:

```console
PS> tsc
PS> node .\build\index.js
```
