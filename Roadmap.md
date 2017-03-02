The following article quickly outlines the roadmap for this project for some general overview. Some items might me moved around a little but will generally be implemented in the order that is being talked about in this document.

## 0.6 – C rewrite
 - Parsing ssh config
 - Easily generate new ssh key and copy it to the respective server
 - Connect to an ssh server (a bit pointless)

## 0.7 – Autogen
 - Generate new keys for servers that are too "old"
 - Update key-ages in ssh config
 - Parse ssh config recursively

## 0.8 – Smartgen
 - Intelligently append and remove from ssh config
 - Daemon to check key ages on ssh event?