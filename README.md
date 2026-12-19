<p align="center">
  <img src="icon.png" width="72" alt="Leet2Git icon" />
</p>

<h1 align="center">Leet2Git</h1>

<p align="center">
  A Chrome extension that pushes every <b>accepted</b> LeetCode solution to your GitHub repo — automatically.
</p>

---

## Why I built it

I wanted my LeetCode practice to show up on GitHub without copying files by hand. The extensions I tried were either unreliable or no longer maintained, so I wrote my own.

You can see it working in my [LeetCode repo](https://github.com/pragatiii27/LeetCode): every file there was pushed by Leet2Git.

## Features

- 🚀 **Auto-push** — submit on LeetCode, get *Accepted*, and the code lands in your repo
- 📂 **Clean file names** — `(number)_(Problem_Name).(ext)`, e.g. `1_Two_Sum.java`, `15_3Sum.py`
- 🔁 **Updates, not duplicates** — re-solving a problem updates the existing file
- 📊 **Stats in the popup** — total solved, Easy / Medium / Hard counts, languages used
- 📝 **Recent submissions** — your latest synced solutions at a glance
- 🌐 **15 languages** — C++, Java, Python, JavaScript, TypeScript, C, C#, Go, Rust, Kotlin, Swift, SQL and more

## How it works

```
LeetCode page
  └─ content_main.js      watches LeetCode's own network calls for an "Accepted" result
      └─ content_isolated.js   passes the result safely to the extension
          └─ background.js      gets problem details (LeetCode GraphQL),
                                builds the file name, and commits it
                                through the GitHub Contents API
popup.html / popup.js     setup form + stats
```

It uses Chrome **Manifest V3**. The only permissions are `storage` plus access to `leetcode.com` and `api.github.com`.

## Install

1. Download this repo (**Code → Download ZIP**) and unzip it, or `git clone` it.
2. Open `chrome://extensions` and switch on **Developer mode**.
3. Click **Load unpacked** and pick the `Leet2Git` folder.
4. Pin the extension and open its popup.

## Set up

In the popup, enter:

| Field | What to put |
|---|---|
| GitHub token | A [fine-grained personal access token](https://github.com/settings/personal-access-tokens/new) with **Contents: Read and write** on your solutions repo only |
| GitHub username | Your username |
| Repository | The repo your solutions should go to (create it first) |

Now solve a problem. When LeetCode says **Accepted**, check your repo.

## Privacy

Your token is saved in Chrome's extension storage on your own computer and is only sent to `api.github.com`. Give it access to just one repo so it can't touch anything else.

## Built with

JavaScript · Chrome Extensions (MV3) · LeetCode GraphQL · GitHub REST API
