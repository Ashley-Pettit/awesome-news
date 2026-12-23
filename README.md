# Awesome News

News about the things you care about. Pick your topics, read it, watch it or have it read to you, and turn the bad news down if you've had enough of it.

## Get started

There's nothing to install and no account to make.

1. [Open Awesome News](https://ashley-pettit.github.io/awesome-news/).
2. Pick what you're interested in.
3. Read, or press listen and have it read to you.

Want fewer grim stories? Use **Show less negative news** in the settings.

**Want it on your phone like a normal app?** Open the link on your phone. On iPhone, tap **Share**, then **Add to Home Screen**. On Android, open the browser menu and tap **Add to Home screen**.

## Ask Claude

**Stuck, or want to know how it works?** Paste this into [Claude](https://claude.ai) (or another AI):

```
Read https://github.com/Ashley-Pettit/awesome-news and help me with the Awesome News app. I'm not technical.
What I want to do is: (put it here)
```

**Want something changed?** [Tell me here](https://github.com/Ashley-Pettit/awesome-news/issues).

---

# The nerdy bit

Everything below is for people who want to know how it works or change it.

## How it fits together

- `app.html` is the app. `build.py` turns it into the pages for each area.
- `fetcher.py` collects the stories.
- `.github/workflows/pages.yml` updates the news and publishes to GitHub Pages through the day, and on every push to `main`.

## Build it on your computer

```sh
pip install -r requirements.txt
python3 build.py
```

## Changing the code

Read [CLAUDE.md](CLAUDE.md) first. Changes come in by pull request, never straight to `main`.
