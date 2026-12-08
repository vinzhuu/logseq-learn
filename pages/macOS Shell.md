tags:: [[macOS]], [[Shell]]
---

- ## Roadmap
	- [[如何学习 macOS Shell]]
	- [[macOS Environment Variable]]
	  logseq.order-list-type:: number
	- [[Zsh]]
	  logseq.order-list-type:: number
	-
- ## Shell 类型
	- macOS 内置了多种 Shell ，执行命令 `cat /etc/shells` 可以查看系统有哪些 Shell
	- ```bash
	  cat /etc/shells
	  # List of acceptable shells for chpass(1).
	  # Ftpd will not allow users to connect who are not using
	  # one of these shells.
	  
	  /bin/bash
	  /bin/csh
	  /bin/dash
	  /bin/ksh
	  /bin/sh
	  /bin/tcsh
	  /bin/zsh
	  ```
- ## 默认 Shell
	- 从 macOS Catalina 版开始， Mac 使用 [[zsh]] 作为默认登录 Shell 和交互式 Shell 。
	- 执行 `echo $SHELL` 可以看到: `/bin/zsh` 。
	-