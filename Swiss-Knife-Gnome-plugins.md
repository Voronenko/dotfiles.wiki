Plans: unify plugins between different workspaces

PopOs flavor

🔵 Another Window Session Manager (another-window-session-manager@gmail.com) v41 /user

🔵 Caffeine (caffeine@patapon.info) v42 /user

🔵 Cosmic Dock (cosmic-dock@system76.com) v71 /system

🔵 Cosmic Workspaces (cosmic-workspaces@system76.com) v6 /system

🔵 ddterm (ddterm@amezin.github.com) v54 /user

🔵 Desktop Icons NG (DING) (ding@rastersoft.com)  /system

🔵 Pop COSMIC (pop-cosmic@system76.com) v1 /system

🔵 Pop Shell (pop-shell@system76.com) v2 /system

🔵 COSMIC X11 Gestures (popx11gestures@system76.com) v14 /system

🔵 Space Bar (space-bar@luchrioh) v22 /user

🔵 Status Area Horizontal Spacing (status-area-horizontal-spacing@mathematical.coffee.gmail.com) v24 /user

🔵 system-monitor (system-monitor@paradoxxx.zero.gmail.com) v-1 /user

🔵 System76 Power (system76-power@system76.com)  /system

🔵 Ubuntu AppIndicators (ubuntu-appindicators@ubuntu.com)  /system


Classic ubuntu favor

🔵 AppIndicator and KStatusNotifierItem Support (appindicatorsupport@rgcjonas.gmail.com) v53 /user

🔵 Applications Menu (apps-menu@gnome-shell-extensions.gcampax.github.com)  /system

🔵 Auto Move Windows (auto-move-windows@gnome-shell-extensions.gcampax.github.com)  /system

🔵 Dash to Dock (dash-to-dock@micxgx.gmail.com) v84 /user

🔵 ddterm (ddterm@amezin.github.com) v54 /user

🔵 Dynamic Panel Transparency (dynamic-panel-transparency@rockon999.github.io) v37 /user

🔵 GNOME Fuzzy App Search (gnome-fuzzy-app-search@gnome-shell-extensions.Czarlie.gitlab.com) v19 /user

🔵 Just Perfection (just-perfection-desktop@just-perfection) v26 /user

🔵 Put Windows (putWindow@clemens.lab21.org) v34 /user

🔵 Status Area Horizontal Spacing (status-area-horizontal-spacing@mathematical.coffee.gmail.com) v24 /user

🔵 system-monitor (system-monitor@paradoxxx.zero.gmail.com) v-1 /user

🔵 Ubuntu AppIndicators (ubuntu-appindicators@ubuntu.com)  /system

🔵 User Themes (user-theme@gnome-shell-extensions.gcampax.github.com)  /system

🔵 Workspace Indicator (workspace-indicator@gnome-shell-extensions.gcampax.github.com)  /system

🔵 Workspace Switch Wraparound (workspace-switch-wraparound@theychx.org) v10 /user


Makefile helpers:

```Makefile

# GNOME specific extensions

# provides way to install gnome extensions programmatically
# exposes two commands: gext, gnome-extensions-cli

install-console-ydotool:
	curl -sLo ~/dotfiles/bin/ydotool https://github.com/ReimuNotMoe/ydotool/releases/download/$(shell curl -s https://api.github.com/repos/ReimuNotMoe/ydotool/releases/latest | grep tag_name | cut -d '"' -f 4)/ydotool-release-ubuntu-latest
	chmod +x ~/dotfiles/bin/ydotool
	curl -sLo ~/dotfiles/bin/ydotoold https://github.com/ReimuNotMoe/ydotool/releases/download/$(shell curl -s https://api.github.com/repos/ReimuNotMoe/ydotool/releases/latest | grep tag_name | cut -d '"' -f 4)/ydotoold-release-ubuntu-latest
	chmod +x ~/dotfiles/bin/ydotoold

install-gnome-extensions-manager:
	pipx install gnome-extensions-cli --system-site-packages

gnome-set-alttab-currentworkspaceonly:
	gsettings set org.gnome.shell.app-switcher current-workspace-only true

# https://extensions.gnome.org/extension/4709/another-window-session-manager/
gnome-another-window-session-manager:  install-console-ydotool
	sudo apt install gir1.2-gtop-2.0 libgtop2-dev
	gext install 4709

# https://extensions.gnome.org/extension/355/status-area-horizontal-spacing/
gnome-status-area-horizontal-spacing:
	gext install 355

# https://extensions.gnome.org/extension/5090/space-bar/
gnome-spacebar-workflows:
	gext install 5090

# https://extensions.gnome.org/extension/3780/ddterm/
gnome-ddterm:
	gext install 3780

# prior gnome 40
gnome-dropdown-terminal:
	rm -rf /tmp/gnome-dropdown-terminal
	git clone https://github.com/zzrough/gs-extensions-drop-down-terminal /tmp/gnome-dropdown-terminal
	rm -rf ~/.local/share/gnome-shell/extensions/drop-down-terminal@gs-extensions.zzrough.org
	mv /tmp/gnome-dropdown-terminal/drop-down-terminal@gs-extensions.zzrough.org ~/.local/share/gnome-shell/extensions/drop-down-terminal@gs-extensions.zzrough.org

# after gnome 40
gnome-dropdown-terminal-quake:
	rm -rf /tmp/gnome-shell-extension-quake-mode
	git clone https://github.com/repsac-by/gnome-shell-extension-quake-mode.git /tmp/gnome-shell-extension-quake-mode
#	rm -rf ~/.local/share/gnome-shell/extensions/quake-mode@repsac-by.github.com
#	mv /tmp/gnome-shell-extension-quake-mode/quake-mode@repsac-by.github.com ~/.local/share/gnome-shell/extensions/quake-mode@repsac-by.github.com
	cd /tmp/gnome-shell-extension-quake-mode && gnome-extensions pack quake-mode@repsac-by.github.com --extra-source={quakemodeapp,indicator,util}.js
	cd /tmp/gnome-shell-extension-quake-mode && gnome-extensions install quake-mode@repsac-by.github.com.shell-extension.zip

gnome-dash-to-dock:
	rm -rf /tmp/dash-to-dock ~/.local/share/gnome-shell/extensions/dash-to-dock@micxgx.gmail.com
	mkdir -p /tmp/dash-to-dock
	curl -sLo /tmp/dash-to-dock/dashtodock.zip https://extensions.gnome.org/extension-data/dash-to-dockmicxgx.gmail.com.v68.shell-extension.zip
	rm -rf  ~/.local/share/gnome-shell/extensions/dash-to-dock@micxgx.gmail.com
	mkdir -p ~/.local/share/gnome-shell/extensions/dash-to-dock@micxgx.gmail.com
	unzip /tmp/dash-to-dock/dashtodock.zip -d ~/.local/share/gnome-shell/extensions/dash-to-dock@micxgx.gmail.com/
	echo "Shell reload is required Alt+F2 r Enter"
#	git clone https://github.com/micheleg/dash-to-dock.git /tmp/dash-to-dock
#	cd /tmp/dash-to-dock && git checkout origin/tmp/gnome-3.36 && make && make install

gnome-unite-shell:
	rm -rf /tmp/gnome-unite-shell
	git clone https://github.com/hardpixel/unite-shell.git /tmp/gnome-unite-shell
	mv /tmp/gnome-unite-shell/unite@hardpixel.eu ~/.local/share/gnome-shell/extensions/unite@hardpixel.eu

# apt-cache show gnome-shell | grep Version
gnome-status-area-horizontal-spacing-prev:
	rm -rf /tmp/status-area-horizontal-spacing-gnome-shell-extension
	git clone git@gitlab.com:p91paul/status-area-horizontal-spacing-gnome-shell-extension.git /tmp/status-area-horizontal-spacing-gnome-shell-extension
	cd /tmp/status-area-horizontal-spacing-gnome-shell-extension && git checkout gnome3.2
	rm -rf ~/.local/share/gnome-shell/extensions/status-area-horizontal-spacing@mathematical.coffee.gmail.com
	mv /tmp/status-area-horizontal-spacing-gnome-shell-extension/status-area-horizontal-spacing@mathematical.coffee.gmail.com   ~/.local/share/gnome-shell/extensions/status-area-horizontal-spacing@mathematical.coffee.gmail.com

gnome-shell-system-monitor:
#	sudo apt install gir1.2-gtop-2.0 gir1.2-nm-1.0 gir1.2-clutter-1.0 gnome-system-monitor
	rm -rf /tmp/gnome-shell-system-monitor-applet
	git clone https://github.com/paradoxxxzero/gnome-shell-system-monitor-applet.git /tmp/gnome-shell-system-monitor-applet
	rm -rf ~/.local/share/gnome-shell/extensions/system-monitor@paradoxxx.zero.gmail.com
	mv /tmp/gnome-shell-system-monitor-applet/system-monitor@paradoxxx.zero.gmail.com ~/.local/share/gnome-shell/extensions/system-monitor@paradoxxx.zero.gmail.com

# Check issue  https://github.com/jwendell/gnome-shell-extension-timezone/issues/41
gnome-shell-extension-timezone:
	git clone https://github.com/jwendell/gnome-shell-extension-timezone.git ~/.local/share/gnome-shell/extensions/timezone@jwendell
	gnome-shell-extension-tool -e timezone@jwendell

gnome-shell-window-corner-preview:
	rm -rf /tmp/window-corner-preview
	git clone https://github.com/medenagan/window-corner-preview.git /tmp/window-corner-preview
	mv /tmp/window-corner-preview/window-corner-preview@fabiomereu.it ~/.local/share/gnome-shell/extensions/window-corner-preview@fabiomereu.it

gnome-shell-gnome-extension-quicktoggler:
	rm -rf /tmp/gnome-extension-quicktoggler
	git clone https://github.com/Shihira/gnome-extension-quicktoggler.git /tmp/gnome-extension-quicktoggler
	mv /tmp/gnome-extension-quicktoggler ~/.local/share/gnome-shell/extensions/quicktoggler@shihira.github.com

gnome-shell-put-windows:
	rm -rf /tmp/gnome-shell-extensions-negesti
	git clone git@github.com:negesti/gnome-shell-extensions-negesti.git /tmp/gnome-shell-extensions-negesti
	rm -rf ~/.local/share/gnome-shell/extensions/putWindow@clemens.lab21.org
	mv /tmp/gnome-shell-extensions-negesti  ~/.local/share/gnome-shell/extensions/putWindow@clemens.lab21.org
# /GNOME specific extensions

```