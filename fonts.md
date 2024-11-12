Dotfiles scheme is a mix of powerline9 (now archived) with theme from ParrotOS, highly customized for personal usage.

Some icons require specific fonts to be loaded.

In order for the theme to render properly, you need a font that has the "Powerline" glyphs. These are used at the start & end of the segments to produce the "powerline" appearance. Additionally, if your font includes any of the expanded glyph set, Powerlevel9k is capable of making use of those to produce a very nice prompt.

Dealing with fonts can be really confusing, and you have multiple options for installing fonts. You can find more details about how fonts, and the various forms of installation described below, work on [the 'About Fonts' page of the Wiki](https://github.com/bhilburn/powerlevel9k/wiki/About-Fonts).

**N.B.:** If Powerlevel9k is not working properly, it is almost always the case that the fonts were not properly installed, or you have not configured your terminal to use a Powerline-patched font - ([you must change it](https://github.com/powerline/fonts/issues/185))!

There are four ways you can get a Powerline font:

### Option 1: Install Powerline Fonts

[](https://github.com/Powerlevel9k/powerlevel9k/wiki/Install-Instructions#option-1-install-powerline-fonts)

You can find the [installation instructions for Powerline Fonts here](https://powerline.readthedocs.org/en/latest/installation/linux.html#fonts-installation). You can also find the raw font files [in this Github repository](https://github.com/powerline/fonts) if you want to manually install them for your OS.

After you have installed Powerline fonts, make the default font in your terminal emulator the Powerline font you want to use.

This is the default mode for `Powerlevel9k`, and no further configuration is necessary.

### Option 2: Use a Programmer Font

[](https://github.com/Powerlevel9k/powerlevel9k/wiki/Install-Instructions#option-2-use-a-programmer-font)

There are now some fonts, meant specifically for software programmers, that not only provide the necessary powerline glyphs but may also have some of the additional glyphs from [Font Awesome](http://fontawesome.io/). The most well-known are [Adobe Source Code Pro](https://github.com/adobe-fonts/source-code-pro) and [Source Code Pro](https://github.com/powerline/fonts/tree/master/SourceCodePro), which are usually available from your OS's package manager.

**NOTE:** The default "programmer" fonts have _some_ of the glyphs, like the segment separators, but are missing many others. If you plan to use anything more than the basic glyphs, you'll need a patched version of those fonts, like those you would find in Options 3 and 4, below.

Once you have installed the font, configure your terminal to use that font. Powerlevel9k should then work immediately, with no additional configuration.

These fonts usually also have some of the icons from the 'Awesome Font' special character set. If you wish to take advantage of the additional glyphs, put the following in your `~/.zshrc` **before you specify the powerlevel9k theme**:

    POWERLEVEL9K_MODE='awesome-fontconfig'
    

### Option 3: Install Awesome-Powerline Fonts

[](https://github.com/Powerlevel9k/powerlevel9k/wiki/Install-Instructions#option-3-install-awesome-powerline-fonts)

Alternatively, you can install [Awesome-Terminal Fonts](https://github.com/gabrielelana/awesome-terminal-fonts), which provide a number of additional glyphs.

You then need to indicate that you wish to use the additional glyphs by defining **one** of the following in your `~/.zshrc` **before you specify the powerlevel9k theme**:

If you use `fontconfig` to install them:

    POWERLEVEL9K_MODE='awesome-fontconfig'
    

If you use [pre-patched fonts](https://github.com/gabrielelana/awesome-terminal-fonts/tree/patching-strategy/patched):

    POWERLEVEL9K_MODE='awesome-patched'
    

### Option 4: Install Nerd-Fonts

[](https://github.com/Powerlevel9k/powerlevel9k/wiki/Install-Instructions#option-4-install-nerd-fonts)

The [Nerd-Fonts](https://github.com/ryanoasis/nerd-fonts) project is an effort to create fonts truly tricked out with as many glyphs as possible. After installing `nerd-fonts` and configuring your terminal emulator to use one, configure Powerlevel9k by putting the following in your `~/.zshrc` **before you specify the powerlevel9k theme**:

    POWERLEVEL9K_MODE='nerdfont-complete'


TLDR:


