# my garden

A planner for students: school, study time, money, work shifts, to-dos, fitness, reading, Bible and content. Each part of your life is a plant that grows as you log time.

You never edit code. The app asks for your name, your program (pre-med, DO, MD or something else), your tabs, your color and your classes.

## Option 1: just use it

1. Open the app link in Safari (iPhone) or Chrome (Android or laptop).
2. Fill in the setup screen and tap **start**.
3. Add it to your home screen: **Share**, then **Add to Home Screen** on iPhone, or the menu, then **Add to Home screen** on Android.
4. On iPhone, open it from the home screen icon before you log much. The icon and Safari can keep separate entries.

Your entries stay on your device. Save a backup now and then: home, then **setup + backup**, then **save backup**.

## Option 2: have your own copy

You need a free GitHub account. This is easiest on a laptop.

1. On this page, tap **Fork**, then **Create fork**.
2. In your fork, open **Settings**, then **Pages**.
3. Under **Branch**, pick **main** and **/ (root)**, then **Save**.
4. Wait a few minutes. Your app is at `https://YOURNAME.github.io/REPOSITORY-NAME/`.

When there's a new version, open your fork and tap **Sync fork**. Your settings and entries aren't in the code, so they stay.

## Keep your phone and laptop in sync

This is optional and works with either option.

**1. Make a private repository for your entries**

- On GitHub, tap **+**, then **New repository**.
- Name it `garden-data` and choose **Private**. The app refuses public ones.

**2. Make a fine-grained token**

- Go to **Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate new token**.
- Repository access: **Only select repositories**, then pick `garden-data`.
- Permissions: add **Contents** and set it to **Read and write**. Leave everything else alone.
- Pick an expiration date, generate it, and copy it. GitHub only shows it once.

**3. Link each device**

- First device: home, then **setup + backup**, then **link this device**.
- Enter `YOURNAME/garden-data` and paste the token.
- Other devices: open the app and tap **link this device** on the setup screen. Don't set up again.

When the token expires, make a new one and link again.

## Keep it private

- Your token is like a password. Never post it, send it or put it in a repository.
- Never save a backup file in a public repository.
- Don't log patient information.

## Good to know

- Change your name, program, tabs or color any time: home, then **setup + backup**, then **set up**.
- Paychecks and taxes are estimates. Add your state tax percent under **work**, then **edit job**.
- Exam formats change. Check the official site before you plan around them.
