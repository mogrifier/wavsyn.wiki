# Welcome!

## Intended use

## Overview

Description of the main product elements

This guide will serve as tips and help for using the Wavsyn tools for making Mirage disk images and the Mirage program editor.

These instructions apply to Windows, Mac, and Linux versions, except where noted.


Description of the user interface

Technical specifications

Index
Glossary



# Logs
Running a process creates logs. These show up in the UI, but are also logged automatically using the electron-log node module. It logs to:

* on Linux: ~/.config/{app name}/logs/{process type}.log
* on macOS: ~/Library/Logs/{app name}/{process type}.log
* on Windows: %USERPROFILE%\AppData\Roaming\{app name}\logs\{process type}.log   

For example, on Windows my main process log is here: C:\Users\eizde\AppData\Roaming\wavsyn\logs\main.log. Each run of a process appends to the log and will will start with a line that looks like this:
[2021-06-29 09:27:09.440] [info]  (user)