# Bootstrap: a new app from the template

Follow this document step by step when creating a new app from `flutter_template`. `processes/` and `PRODUCT_OWNER_PLAYBOOK.md` stay in the template: every app follows the master copy here and keeps none of its own, so a change to the process reaches every app at its next session. It fits into the whole process in `processes/CLAUDE.md`: steps 1 to 3 are stage 2 (new repo), step 4 is stage 3 (product definition) and steps 5 to 11 are stage 4 (finish set-up).

**Before you start:** the idea has a brief in `~/Developer/appIdeas/ideas/<idea>/brief.md` that says "Decision: build".

**Stephen's steps:** Claude does every step it can. Steps that need Stephen's browser or accounts (the Firebase console, App Store Connect, pushing) are handed over as numbered click-by-click instructions, together, at the point they are needed.

---

## Step 1: Copy the template into a new folder

```bash
# Replace <appname> with the project slug (e.g. mealplanner, lifeuk)
rsync -av --exclude='.git' --exclude='build/' --exclude='.dart_tool/' \
  --exclude='ios/Runner/GoogleService-Info.plist' --exclude='android/app/google-services.json' \
  --exclude='processes/' --exclude='PRODUCT_OWNER_PLAYBOOK.md' \
  /Users/stephenmcnicholas/Developer/flutter_template/ \
  /Users/stephenmcnicholas/Developer/<appname>/
cd /Users/stephenmcnicholas/Developer/<appname>
git init
git add -A
git commit -m "chore: initialise from flutter_template"
```

From here on, work in the new folder. Commit to a branch, not `main`, after this first commit: `git checkout -b stephen/bootstrap`.

---

## Step 2: Rename the app identity

**Four places to update.** Replace `com.fytter.app` / `com.example.fytter` / `fytter` with your new values.

### pubspec.yaml

```yaml
name: <appname>          # e.g. mealplanner
description: "<One line description>"
```

### iOS bundle ID

Edit `ios/Runner.xcodeproj/project.pbxproj`, replacing every occurrence of `com.fytter.app` with your bundle ID (e.g. `com.stephenmcnicholas.mealplanner`):

```bash
sed -i '' 's/com\.fytter\.app/com.stephenmcnicholas.<appname>/g' \
  ios/Runner.xcodeproj/project.pbxproj
```

Verify: `grep PRODUCT_BUNDLE_IDENTIFIER ios/Runner.xcodeproj/project.pbxproj`

### Android application ID

Edit `android/app/build.gradle.kts`, replacing `com.example.fytter`:

```bash
sed -i '' 's/com\.example\.fytter/com.stephenmcnicholas.<appname>/g' \
  android/app/build.gradle.kts
```

### App display name

- **iOS:** edit `ios/Runner/Info.plist` → `CFBundleDisplayName` and `CFBundleName`
- **Android:** edit `android/app/src/main/AndroidManifest.xml` → `android:label`

```bash
# iOS
/usr/libexec/PlistBuddy -c "Set :CFBundleDisplayName <Display Name>" ios/Runner/Info.plist
/usr/libexec/PlistBuddy -c "Set :CFBundleName <Display Name>" ios/Runner/Info.plist

# Android: edit android:label in AndroidManifest.xml manually or via sed
sed -i '' 's/android:label="[^"]*"/android:label="<Display Name>"/' \
  android/app/src/main/AndroidManifest.xml
```

### Rename the database file

Edit `lib/src/data/app_database_connection_io.dart`, changing `fytter.sqlite` to `<appname>.sqlite`.

---

## Step 3: Add the docs and the brief

```bash
cp -R /Users/stephenmcnicholas/Developer/flutter_template/processes/docs-skeleton docs
cp /Users/stephenmcnicholas/Developer/appIdeas/ideas/<idea>/brief.md docs/brief.md
```

Fill in the date in `docs/STATUS.md`. The brief now lives in this repo; add a line to the appIdeas README saying where it went.

---

## Step 4: Define the product

Ask Stephen one question at a time, each with a recommendation, until no product decision is open. Start from the brief's openings, risks and open questions. Cover:
- who the first users are and what they must be able to do
- the first milestone and what "done" means for it
- how it charges, and the price to test
- which modules to keep (read each `modules/<name>/MODULE.md` first)
- the names of the main things in the app, for the glossary

Record each answer in `docs/decisions.md` as it is given. Then:

```bash
cp /Users/stephenmcnicholas/Developer/flutter_template/processes/project-claude-md-template.md CLAUDE.md
```

Fill in every section. This replaces the template's own `CLAUDE.md` in this project; the template's technical conventions stay in `flutter_template/CLAUDE.md`.

---

## Step 5: Strip unused modules

Read the project CLAUDE.md → **Active modules** table. For each module marked **No**, follow its removal checklist in `modules/<name>/MODULE.md` exactly.

Commit after all removals:

```bash
git add -A
git commit -m "chore: strip unused modules per project spec"
```

---

## Step 6: Connect Firebase

This is Stephen's step, so give him click-by-click instructions. In the Firebase console he creates the project (if it doesn't exist yet) and adds two apps (iOS + Android) with the bundle ID / application ID from Step 2.

Claude places the files he downloads:

**iOS:**
1. Download `GoogleService-Info.plist`
2. Place at `ios/Runner/GoogleService-Info.plist`
3. Open Xcode (`open ios/Runner.xcworkspace`) and drag the plist into the Runner group, making sure "Copy items if needed" is checked

**Android:**
1. Download `google-services.json`
2. Place at `android/app/google-services.json`

These files contain API keys. They are in `.gitignore`. Do not commit them. The template's own copies (Fytter's) are excluded from step 1's copy; if either file exists before this step, it is not this app's, so delete it.

Also set the Firebase project ID in `.firebaserc` (the template holds the placeholder `<firebase-project-id>`).

---

## Step 7: Install dependencies and regenerate code

```bash
flutter pub get
dart run build_runner build --delete-conflicting-outputs
```

Expected: `app_database.g.dart` generated, no errors.

---

## Step 8: First run on the simulator

```bash
flutter run -d "iPhone 16"
```

Expected: app launches to splash screen. No red screen, no crash.

If the app crashes, read the error. The most common causes:
- Firebase not configured (missing plist / json)
- A module removal left a dangling import (run `flutter analyze`)

---

## Step 9: Create the GitHub repo and board

```bash
gh auth status   # must show stephenmcnicholas as the active account
gh repo create stephenmcnicholas/<appname> --private \
  --description "<one line description>" --source=. --remote=origin
gh project create --owner stephenmcnicholas --title "<App name>"
```

Don't push. Add single-select **Area** and **Round** fields to the board (`gh project field-create`). Create the first milestone with `gh api repos/stephenmcnicholas/<appname>/milestones -f title="<M1 name>"`.

---

## Step 10: Set up the launch plan page

Run `/launch-plan setup` in the new repo. It writes `.claude/launch-plan.json` (hidden from git) and publishes the private launch plan page. Put the page link in `CLAUDE.md` under GitHub.

---

## Step 11: Commit, merge and hand over the push

```bash
git add -A
git commit -m "chore: bootstrap complete, app runs on the simulator"
git checkout main && git merge --no-ff stephen/bootstrap
```

Give Stephen the push command, `cd /Users/stephenmcnicholas/Developer/<appname> && git push -u origin main`, also copied to the clipboard with `pbcopy`.

Next comes stage 5 in `processes/CLAUDE.md`: plan the milestones from the goal down.
