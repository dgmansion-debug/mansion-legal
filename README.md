# Mansion of Whispers - Legal Site

This folder is a complete static legal site for GitHub Pages.

Files:

- `index.html`
- `privacy.html`
- `terms.html`
- `support.html`
- `styles.css`

## 1. Replace these placeholders

Open the files in any text editor and replace:

| Placeholder | Replace with |
|---|---|
| `[YOUR SUPPORT EMAIL]` | Your dedicated support email, for example `mansionofwhispers.support@gmail.com` |
| `[YOUR SUPPORT FORM URL]` | Your Google Form, Tally, or other contact-form URL |
| `[YOUR JURISDICTION]` | Your country/state for the Terms governing-law section |
| `Nephalem Works` | Your legal name or studio name, if different |

The Privacy Policy and Terms are templates. Have a qualified lawyer review them
before release if possible.

## 2. Publish with GitHub Desktop

1. Open **GitHub Desktop**.
2. Choose **File -> Add Local Repository**.
3. Select this folder:
   `C:\Users\daved\Documents\MansionOfWhispers-Legal`
4. If GitHub Desktop says it is not a Git repository, choose
   **create a repository** and point it at this folder.
5. Review the changed files.
6. Enter a summary such as `Add legal and support pages`.
7. Click **Commit to main**.
8. Click **Publish repository**.
9. Repository name: `mansion-legal`.
10. **Uncheck Private.** GitHub Pages on a free account requires a public repository.
11. Click **Publish repository**.

## 3. Turn on GitHub Pages

1. In GitHub Desktop, click **View on GitHub**.
2. Open **Settings -> Pages**.
3. Under **Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/ (root)**
4. Click **Save**.
5. Wait 1-2 minutes.

Your URLs will be:

```text
https://YOUR-USERNAME.github.io/mansion-legal/
https://YOUR-USERNAME.github.io/mansion-legal/privacy.html
https://YOUR-USERNAME.github.io/mansion-legal/terms.html
https://YOUR-USERNAME.github.io/mansion-legal/support.html
```

Test all four in incognito mode on a phone.

## 4. Add the URLs to the game and stores

In Unity, select the `MansionMysteryGame` object and set:

```text
Privacy Policy Url = https://YOUR-USERNAME.github.io/mansion-legal/privacy.html
Terms Of Use Url   = https://YOUR-USERNAME.github.io/mansion-legal/terms.html
Support Email      = your dedicated support email
```

Store consoles:

- Google Play: Privacy Policy URL, support email, Data Safety, ads declaration,
  content rating, target audience.
- Apple App Store: Privacy Policy URL, Support URL, App Privacy answers,
  age rating.

## 5. Updating the site

1. Edit the HTML files.
2. Open GitHub Desktop.
3. Review changes.
4. Commit to main.
5. Push origin.
6. GitHub Pages updates automatically.

## 6. Important notes

- Do not leave `example.com` or `[YOUR ...]` placeholders in the published pages.
- Do not use a private GitHub repository for free GitHub Pages.
- Do not put your personal email on the public pages. Use a dedicated support
  address or a contact form.
- Google Play displays your developer contact email publicly. A dedicated
  support email is strongly recommended.
- Cloud Save creates a pseudonymous Firebase account. Google Play may require an
  in-app account/data deletion path. The support page handles deletion requests,
  but consider adding a **Delete Cloud Data** button in the game as well.
- If you enable Firebase Crashlytics, keep the crash-report section in the
  Privacy Policy. If you do not enable it, remove that section.
- The Terms and Privacy Policy are templates, not legal advice.
