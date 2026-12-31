<p align="center">
  <img src="assets/logo.svg" alt="vmscope logo: a heron" width="180">
</p>

<h1 align="center">vmscope</h1>

Some scripts hide their program. What you download is an array of numbers, the *bytecode*, and a small interpreter that runs it, a *virtual machine* (VM) written in JavaScript. Reading the script shows you the interpreter. The program is in the numbers.

vmscope is a command line debugger for such scripts. It opens the page in Chrome, finds the loop that reads the bytecode, and checks at real stops that it reads the instructions the way the page does.

It also helps you see how a page behaves from one visit to the next. Some visits get through a bot check and others do not. vmscope records the scripts, requests and cookie names of each visit and puts them side by side. It shows what differed. It does not see how a server decides.

- **For:** reverse engineers and security researchers who look at obfuscated scripts, for example bot checks.
- **You get:** the bytecode as files, the checked instructions in order, a table of what differed between visits, and a recording of each run that others can check without a browser.
- **Runs on:** Chrome on macOS.
- **Status:** not released. The code is not in this repository yet.

## What it adds to CDP

vmscope drives Chrome through the Chrome DevTools Protocol (CDP). CDP can stop a script, step it and read its variables. It does not know what a VM is.

| | CDP alone | vmscope |
|---|---|---|
| Find the VM | gives you the script's text | finds the loop that reads the bytecode |
| Be there in time | a script can finish before your breakpoint is set | holds every script before it runs, also in iframes, workers and `eval` |
| Know the instruction | shows variables, not what they mean | computes the next instruction number (*opcode*) itself and compares it with the page's |
| Know what you missed | says nothing | records the gaps it knows of, and never reads silence as "it did not run" |
| Vendor scripts | knows no vendor | works on Cloudflare and Humbucker today, without code made for one vendor |
| Check it later | the session is gone | `vmscope verify` works out the result again from the saved files |

## Vendors

Measured on live pages on 30 December 2026, with Chrome 159 on macOS.

| Vendor | Result | What was seen |
|---|---|---|
| **Cloudflare** (challenge page and Turnstile) | ✅ verified | All 6 loops in one full visit, 3 in the page and 3 in the widget. Over 3 visits, each with a new build, 333 of 333 checks matched. Two of these visits were cut short. |
| **Humbucker** | ✅ verified in part | 6 of 9 loops in each of 4 visits. The other 3 never ran. |
| **DataDome** | ❔ open | One page visited, no loop found in its script. We do not know if it holds a VM. |
| **Akamai** | ⬜ not tested yet | The page we visited showed no script. |
| **Kasada** | ⬜ not tested yet | The page we visited showed no Kasada script. |

vmscope looks for the shape of the loop, not for a vendor. A new build needs no update as long as its loop has a known shape.

It does not solve or bypass a challenge. With `--person` you can solve one yourself in the window, and vmscope shows page by page what it saw before and after.

## How it works

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#13262b", "primaryTextColor": "#e8f1ee", "primaryBorderColor": "#3f7f80", "lineColor": "#6fb7b4", "textColor": "#e8f1ee", "edgeLabelBackground": "#0d1117", "fontSize": "17px"}, "flowchart": {"wrappingWidth": 330, "nodeSpacing": 40, "rankSpacing": 38}}}%%
flowchart TB
    vendor["Vendor script<br/>Cloudflare, Humbucker, ..."] --> hold
    site["Any other script on the page"] --> hold
    hold["1 · Hold it before it runs"] --> find["2 · Find the loop, set breakpoints"]
    find --> stop["3 · Let it run until the loop reads<br/><code>op = code[pc]</code>"]
    stop -->|"code is 17, 4, 92, 8 and pc is 2"| compute["4 · Compute: op must be 92"]
    stop -->|"one step later"| page["The page's own op is 92"]
    compute --> compare{"5 · Same?"}
    page --> compare
    compare -.->|"next check"| stop
    compare --> save[("6 · Save scripts, events, gaps")]
    save --> result["7 · Work out the result from the files"]
    result --> yes(["Dispatch verified"])
    result --> no(["No verdict, and why"])

    classDef box fill:#13262b,stroke:#3f7f80,color:#e8f1ee
    classDef hot fill:#ffa62b,stroke:#ffa62b,color:#12333a
    class vendor,site,hold,find,stop,compute,page,save,result,no box
    class compare,yes hot
```

The numbers are an example. The page's script is not changed, and values are read without running the page's code. Each script is parsed in a separate process with limits on time and memory, because it is untrusted.

**`Dispatch verified`** means that every check that gave an answer matched, at 16 stops per loop unless you ask for more. A single mismatch means no verdict for that loop. It does not mean that every instruction was checked, or that you now know what the program does.

## Commands

```sh
vmscope run https://example.com --save out   # visit the page and save what was seen
vmscope verify out                           # check the recording again, without a browser
vmscope trace out                            # list the checked instructions in order
vmscope code out bytecode                    # write the bytecode to files
vmscope diff before after                    # compare one loop in two recordings of 3 or more runs
vmscope explain VMS-RUN-001                  # explain a result code
vmscope compare-watch https://example.com    # visit with and without the debugger, show what differs
vmscope mcp --dir recordings                 # let an AI agent use these commands (MCP)
```

All but `mcp` can print JSON with `--json`. The MCP server only reads saved recordings. An agent can open pages only if you add `--allow-run`.

A recording holds full addresses and response bodies. Look through it before you share it. Use vmscope only on pages you are allowed to examine.

## Limits

- **A sample, not a full trace:** 16 stops per loop, 64 at most, and up to 16 loops per run. For every instruction, a patched browser engine such as [firefox-reverse](https://github.com/WhiteNightShadow/firefox-reverse) is the better choice today.
- **Known loop shapes only.** If it finds none, the page can still have a VM. It does not look inside WebAssembly.
- **A blind moment in Chrome 159:** after a page asks for another document, no breakpoint stops until that document arrives or the request ends. vmscope records it.
- **It can be noticed.** Stops take time, and a page can measure time. `compare-watch` shows what differed with and without them, but not why.
- **Only Chrome on macOS** is tested. The current version has not run on Linux yet. Other browsers and systems are not supported.

## Roadmap

✅ works today, 🔨 being worked on, ⬜ planned. No dates.

| | Before the first release |
|---|---|
| ✅ | Hold every script before it runs, also in iframes, workers and `eval` |
| ✅ | Find the loops and check their opcodes at real stops |
| ✅ | Save a run and verify it without a browser |
| ✅ | Trace, bytecode export, comparing two recordings |
| ✅ | `--person`: act in the page yourself, see each page before and after |
| ✅ | `compare-watch`: visit a page with and without the debugger, and see what differs |
| ✅ | MCP server, so that an AI agent can use vmscope |
| 🔨 | How a visit ended: passed, refused, still at a challenge, or in a loop |
| ⬜ | Compare a normal, an incognito and a returning visit |
| ⬜ | List what differed between visits that passed and visits that failed |
| ⬜ | Which script and line sent a request, as far as Chrome tells |
| ⬜ | One report per run that lists everything loaded and everything missed |
| ⬜ | Which browser values a script reads, and which it looked for and did not find |
| ⬜ | `disasm`: a listing of the bytecode that marks each line as observed or computed |
| ⬜ | Akamai, Kasada and DataDome on live pages |
| ⬜ | Tested on Linux |

| | Later |
|---|---|
| ⬜ | Trace every instruction instead of a sample |
| ⬜ | Show only a part of a long trace |
| ⬜ | Read values at a place you choose, also in scripts without a VM |
| ⬜ | Report what changed between two builds of a script |
| ⬜ | Search a recording for a value, and list the strings decoded at run time |
| ⬜ | Vendor packs: how to recognize one vendor's challenge and which stages it should show, so that a missing one is reported |
| ⬜ | WebAssembly |
| ⬜ | Desktop: Edge, Brave, Firefox, Safari |
| ⬜ | Android: Chrome, Firefox |
| ⬜ | iOS: Safari, Chrome, Firefox |
| ⬜ | Windows |

## License

MIT
