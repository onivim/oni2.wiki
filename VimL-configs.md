# VimL support

The extend of VimL / init.vim / vimrc support is still TBD - but I'd like to collect a set of configurations for us to test against once we get to that point.

Ideally - we could seamlessly support both `init.vim` and VSCode configuration files (even together!). The tricky aspect is that Onivim 2 owns some pieces of the editor stack that traditionally Neovim would own - like the view / windowing layer. Supporting the breadth of configuration options and, importantly, ensuring a high-quality experience means a lot of testing.

We may at some point expose an 'experimental-use-at-your-own-risk' configuration setting to bring in `init.vim`, as well.


Configs for us to track compatibility - feel free to add yours!
- https://github.com/NullVoxPopuli/dotfiles/blob/master/home/.config/nvim/init.vim
- https://github.com/CrossR/dotfiles/tree/master/neovim/.config/nvim





