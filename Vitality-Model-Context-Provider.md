# Vitality Model Context Provider for Figma in project

- You need to follow this [link](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Figma-MCP-server) guide if you wish to integrate the MCP server of Figma in the project.

- Once it is done, you should have something like this 
```bash
.vscode
└── mcp.json
```

- JSON structure
```json
{
	"servers": {
		"Figma MCP": {
			"url": "https://mcp.figma.com/mcp",
			"type": "http"
		}
	},
	"inputs": []
}
```

## Why do you need the MCP ?

If you have Copilot, you can choose the Designer chatmode that relies on the local file .github/chatmodes/Designer.chatmode.md. This chatmode relies on the mcp to replicate accurately the original design because it can fetch a frame easily with the Figma API. Actually, the chatmode is quite useless if you don't configurate the MCP as well. You will be prompted to authenticate with your Figma account that has access to the Vitality design.
