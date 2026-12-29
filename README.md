# 404rez

I contribute to Python and TypeScript tools. I like bugs that fit into a small example, like two listeners sharing a callback or a single keystroke leaving a shell command unreadable.

## Featured project

[**HexCord**](https://github.com/404rez/HexCord) is a Discord desktop mod built on Vencord. I built a searchable plugin library and an offline CSS studio so you can preview theme changes before applying them.

[Release notes and downloads](https://github.com/404rez/HexCord/releases/latest)

## Selected contributions

| Project | What changed |
| :--- | :--- |
| [flake8-bugbear · #825](https://github.com/PyCQA/flake8-bugbear/pull/825) | Stopped a Python lint rule from flagging valid BeautifulSoup searches that use a compiled regular expression. |
| [Octane · #3950](https://github.com/octanejs/octane/pull/3950) | Kept a live feed connected when one of two subscribers using the same callback unsubscribes. |
| [PixInsight Connector · #66](https://github.com/mxcoppell/pixinsight-connector/pull/66) | Preserved long strings in astronomical image metadata when a FITS header spans multiple blocks. |
| [Local Shell MCP · #828](https://github.com/fwerkor/local-shell-mcp/pull/828) | Fixed a Unix input path where Backspace could leave part of a UTF-8 character in a command. |

## A closer look at the UTF-8 fix

Type `é` in a shell and press Backspace. Which bytes should the shell remove?

In the Unix pipe fallback, `é` takes two bytes, `C3 A9`. The old handler removed only `A9`, leaving an invalid byte in the input. The fix removes the entire code point. The regression test covers one- through four-byte characters, including edits sent separately from the original text.

[Read the patch and tests →](https://github.com/fwerkor/local-shell-mcp/pull/828/files)

[Browse merged contributions](https://github.com/search?q=is%3Apr+author%3A404rez+is%3Amerged+-user%3A404rez&type=pullrequests)

<sub>These contributions used OpenAI Codex for implementation, testing, and submission. Each link includes the patch and its review history.</sub>
