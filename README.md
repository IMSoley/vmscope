<p align="center">
  <img src="assets/logo.svg" alt="vmscope logo: a heron" width="180">
</p>

<h1 align="center">vmscope</h1>

**vmscope is a command line debugger for virtual machines written in JavaScript, the kind that bot checks such as Cloudflare use to hide their code. It opens the page in Chrome, finds the loop that runs the hidden program, checks at real stops that it reads the instructions correctly, and compares visits to show what differed between them.**

- **For:** reverse engineers and security researchers who look at obfuscated scripts, for example bot checks.
- **You get:** the bytecode as files, the checked instructions in order, a table of what differed between visits, and a recording of each run that others can check without a browser.
- **Runs on:** Chrome on macOS. Linux is being tested.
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

vmscope looks for the shape of a VM, not for a vendor's name. When a vendor ships a new build, vmscope keeps working as long as the loop still has a known shape.

| Vendor | Status | Where it stands |
|---|---|---|
| **Cloudflare** (challenge page and Turnstile) | ✅ works | All 6 VM loops checked on a live page, 3 in the page and 3 in Turnstile. 333 of 333 checks matched, across three different builds. |
| **Humbucker** | ✅ works | 6 VM loops checked on a live page, in every one of 4 visits. 3 more were found, but the page did not run them. |
| **DataDome** | 🔨 work in progress | The VM in its slider captcha is analyzed. Support is being built now. |
| **Akamai** | 🔨 work in progress | The VM is analyzed from saved scripts. Support is planned next. |
| **Kasada** | 🔨 work in progress | The VM is analyzed from saved scripts. Support is planned next. |
| **F5 Shape** | 🔨 work in progress | The VM is analyzed from saved scripts. Support is planned next. |

Cloudflare and Humbucker were measured on 30 December 2026 with Chrome 159 on macOS. More vendors will follow.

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
    stop -->|"a few steps later"| page["The page's own op is 92"]
    compute --> compare{"5 · Same?"}
    page --> compare
    compare -.->|"next check"| stop
    compare --> save[("6 · Save scripts and events")]
    save --> result["7 · Work out the result from the files"]
    result --> yes(["Dispatch verified"])
    result --> no(["No verdict, and why"])

    classDef box fill:#13262b,stroke:#3f7f80,color:#e8f1ee
    classDef hot fill:#ffa62b,stroke:#ffa62b,color:#12333a
    class vendor,site,hold,find,stop,compute,page,save,result,no box
    class compare,yes hot
```

The numbers are an example. The page's script is not changed. For some loops, vmscope runs a copy of the page's own decoding step, and Chrome refuses it if it would change anything in the page. Each script is parsed in a separate process with limits on time and memory, because it is untrusted.

**`Dispatch verified`** means that every check that gave an answer matched. vmscope aims for 16 matching checks per loop. If the page ends earlier, 4 can be enough, and the output says how many there were. A single mismatch means no verdict for that loop. It does not mean that every instruction was checked, or that you now know what the program does.

## Commands

```sh
vmscope run https://example.com --save out   # visit the page and save what was seen
vmscope verify out                           # check the recording again, without a browser
vmscope trace out                            # list the checked instructions in order
vmscope code out bytecode                    # write the bytecode to files
vmscope diff before after                    # compare one loop in two recordings, each made with --repeat 3
vmscope explain VMS-RUN-001                  # explain a result code
vmscope compare https://example.com --vary level=off,full   # with and without the debugger: what differs?
vmscope mcp --dir recordings                 # let an AI agent read your recordings (MCP)
```

If a page has more than one loop, `trace` and `diff` list them, and you choose one with `--subject`. `--vary` also takes `profile=fresh,incognito` and a few other settings.

All but `mcp` can print JSON with `--json`. The MCP server only reads saved recordings. An agent can open pages only if you add `--allow-run`.

A recording holds full addresses and the text of every script. Look through it before you share it. Use vmscope only on pages you are allowed to examine.

## Limits

- **A sample, not a full trace:** 16 matching checks per loop, up to 64 if you ask for them, and up to 16 loops per run. Tracing every instruction is on the roadmap.
- **Known loop shapes only.** If it finds none, the page can still have a VM. It does not look inside WebAssembly.
- **A blind moment in Chrome 159:** after a page asks for another document, no breakpoint stops until that document arrives or the request ends. vmscope records it.
- **It can be noticed.** Stops take time, and a page can measure time. `compare` can also visit a page without the debugger and show what differed, but not why.
- **Chrome only,** tested on macOS. On Linux, 1,150 offline tests and 33 of 35 tests in Chrome passed on 31 December 2026. The other two need a screen, and the server had none. Other browsers and systems are not supported.

## Roadmap

✅ works today, 🔨 being worked on, ⬜ planned. No dates.

| | Before the first release |
|---|---|
| ✅ | Hold every script before it runs, also in iframes, workers and `eval` |
| ✅ | Find the loops and check their opcodes at real stops |
| ✅ | Save a run and verify it without a browser |
| ✅ | Trace, bytecode export, comparing two recordings |
| ✅ | `--person`: act in the page yourself, see each page before and after |
| ✅ | `compare`: visit a page several times with one thing changed, such as the debugger or an incognito window, and see what differs |
| ✅ | MCP server, so that an AI agent can use vmscope |
| 🔨 | How a visit ended: passed, refused, still at a challenge, or in a loop |
| ⬜ | Compare a first visit with a returning one |
| 🔨 | List what differed between visits that passed and visits that failed |
| ⬜ | Which script and line sent a request, as far as Chrome tells |
| ⬜ | One report per run that lists everything loaded and everything missed |
| ⬜ | Which browser values a script reads, and which it looked for and did not find |
| ⬜ | `disasm`: a listing of the bytecode that marks each line as observed or computed |
| 🔨 | Count how often each part of a script ran, without the debugger |
| 🔨 | Show only a part of a long trace |
| 🔨 | DataDome, Akamai, Kasada and F5 Shape on live pages |
| 🔨 | Tested on Linux |

| | Later |
|---|---|
| ⬜ | Trace every instruction instead of a sample |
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

[MIT](LICENSE)
