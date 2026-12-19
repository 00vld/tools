# Terminal tools

I keep my shell configuration and setup notes here so I can rebuild my terminal on a fresh machine. If you only need one piece, start with its folder.

| Component | What’s inside |
| --- | --- |
| [Zsh](Terminal/.zshrc) | My shell configuration, aliases and functions |
| [tmux](Terminal/tmux/) | My tmux configuration and a VPN status script |
| [Fastfetch](Terminal/fastfetch/) | System information layout and setup instructions |
| [fzf](Terminal/fzf_bash/) | Installation and Zsh integration for fuzzy search |
| [VPN](Terminal/vpn_bash/) | How I organize VPN profiles, scripts and logs |

## Getting started

```bash
git clone https://github.com/00vld/tools.git
cd tools/Terminal
ls -la
```

The dotfiles are hidden by default. Compare them with your existing configuration before copying anything. I’d start with the [Fastfetch guide](Terminal/fastfetch/README.md) if you just want to try the layout.
