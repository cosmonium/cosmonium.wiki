Cosmonium can run scripts to automate navigation and perform space tours. Currently only Celestia CEL language is supported.

## CEL Scripting

#### Introduction

A CEL Script is text file containing a list of sequential commands. The script must start with an open bracket **{** and end with a closing bracket **}**

All the commands have the following format :

`command { parameter1 value1 parameter2 value2 ... }`

### Example

```
{
  select {object "Sol/Earth"}
  follow {}
  goto   {time 3.0  distance 6.0}
  wait   {duration 2.0}
}
```

### List of commands

Todo

### Reference

[CEL Scripting](https://en.wikibooks.org/wiki/Celestia/Cel_Scripting) in Celestia Wikibook
