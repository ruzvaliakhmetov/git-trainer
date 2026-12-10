# Git Trainer

A terminal in your browser for practising Git and basic shell commands. It is just a black screen with a blinking cursor.

**▶ Open it:** https://ruzvaliakhmetov.github.io/git-trainer/

Everything is simulated in JavaScript: the file system, the repository and "GitHub". Nothing is installed or sent anywhere, so you can make mistakes without worrying.

## What you can practise

- **Shell:** `pwd`, `ls`, `cd`, `mkdir`, `touch`, `cat`, `echo > / >>`, `rm`, `mv`, `cp`, `tree`, `clear`, `&&`
- **Git:** `init`, `status`, `add`, `commit`, `log`, `diff`, `restore`, `reset`, `branch`, `switch` / `checkout`, `merge` (with conflicts), `remote`, `push`, `fetch`, `pull`, `clone`, `show`

## Lessons

| # | Lesson | Commands |
|---|--------|----------|
| 1 | Terminal navigation | `pwd`, `ls`, `cd`, `mkdir`, `touch`, `echo`, `cat` |
| 2 | First repository | `init`, `status`, `add`, `commit`, `log` |
| 3 | Changes, diff and undo | `diff`, `diff --staged`, `log --oneline`, `restore` |
| 4 | Branches and merging | `branch`, `switch`, `merge` |
| 5 | Merge conflict | resolving a conflict by hand |
| 6 | GitHub: remote, push, pull | `remote add`, `push -u`, `fetch`, `pull` |
| 7 | Clone and a Pull Request branch | `clone`, `switch -c`, pushing a new branch |

The trainer checks each step automatically. It also has a free **sandbox** mode where a simulated colleague can push commits, so you can practise `pull` and handle a rejected `push`. The example files come from type design: `.glyphs`, `features.fea` and kerning pairs.

## Commands and shortcuts

| Input | Action |
|-------|--------|
| `lessons` · `lesson N` · `next` | list lessons, start lesson N, go to the next one |
| `hint` · `skip` · `reset` | show a hint, do this step for me, restart the lesson |
| `sandbox` · `colleague` | free mode, a colleague pushes a commit |
| `help` · `git help` | shell / git cheat sheet |
| Option+R / Alt+R or `lang` | switch the language between English and Russian |
| Option+F / Alt+F or `fullscreen` | full screen (Esc to exit) |
| ↑ ↓ · Tab · Ctrl+C · Ctrl+L | command history, completion, cancel the line, clear the screen |

The browser remembers your language and completed lessons in local storage.

## Run it yourself

It is a static site with no build step or dependencies (only a web font from Google Fonts):

```
index.html              the whole trainer
manifest.webmanifest    web app manifest (standalone mode)
sw.js                   service worker (offline mode)
icons/                  favicons and app icons
```

Open `index.html` in a browser, or host the folder anywhere. All paths are relative, so it works from a subfolder such as `/git-trainer/`.

- **GitHub Pages:** go to Settings → Pages → Deploy from a branch → `main` / root.
- **Netlify Drop:** drag the folder onto https://app.netlify.com/drop.

---

## Install as an app

The trainer has a web app manifest, so it can run in its own window without the browser UI:

- **Chrome / Edge:** click the install icon in the address bar, or go to menu → *Install Git Trainer*.
- **Safari (macOS):** File → *Add to Dock*.
- **iPhone / iPad:** Share → *Add to Home Screen*.

It works offline too: after the first visit a service worker keeps a copy of the trainer, and when you are online it fetches the latest version automatically.

## По-русски

Тренажер Git и терминала прямо в браузере: https://ruzvaliakhmetov.github.io/git-trainer/

В нем 7 уроков с проверкой каждого шага (навигация, коммиты, ветки, конфликты, push/pull, clone) и свободная песочница. Файлы и «GitHub» здесь симулированные, поэтому ошибаться можно смело. Язык интерфейса переключается по Option+R / Alt+R или командой `lang`, полный экран включается по Option+F / Alt+F. Тренажер можно установить как отдельное приложение: в Chrome через значок установки в адресной строке, в Safari через «Файл → Добавить в Dock», на iPhone через «Поделиться → На экран «Домой»». После первого открытия тренажер работает и без интернета.
