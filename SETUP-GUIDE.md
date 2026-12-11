# AI GenMat GitHub Organization Profile README

This package contains the files for the public AI GenMat organization profile README and the steps to publish them.

## Package contents

```text
github-repo/
└── profile/
    ├── README.md
    └── assets/
        └── ai-genmat-header.svg
```

The `github-repo` folder contains the files that belong at the root of the GitHub repository named `.github`. Do not create a nested folder named `github-repo` on GitHub.

## Publish the organization README

### 1. Open the AI GenMat organization

Sign in to GitHub using an account that has **Owner** permissions in the AI GenMat organization.

Open the AI GenMat organization page and go to its **Repositories** tab.

### 2. Create the special profile repository

Create a new repository with these settings:

| Setting | Value |
|---|---|
| Owner | AI GenMat organization |
| Repository name | `.github` |
| Visibility | Public |
| Initialize with a README | Optional |

GitHub requires a public repository named `.github` for a public organization profile README.

### 3. Add the profile README

1. Open the new `.github` repository.
2. Select **Add file** → **Create new file**.
3. In the filename field, enter exactly `profile/README.md`.
4. On your computer, open `github-repo/profile/README.md` from this package and copy its complete contents.
5. Paste the contents into the GitHub editor.
6. Commit the file with a message such as `Add AI GenMat organization profile README`.

GitHub creates the `profile` folder automatically when you use the path `profile/README.md`.

### 4. Add the SVG header

1. In the same `.github` repository, select **Add file** → **Create new file**.
2. Enter exactly `profile/assets/ai-genmat-header.svg` as the filename.
3. Open `github-repo/profile/assets/ai-genmat-header.svg` from this package and copy its complete contents.
4. Paste the SVG code into the GitHub editor.
5. Commit the file with a message such as `Add AI GenMat profile header`.

GitHub creates the `assets` folder automatically. The README already points to this exact relative path: `./assets/ai-genmat-header.svg`.

### 5. Verify the organization profile

Open the AI GenMat organization page and select the **Overview** tab.

The profile README should appear on the Overview page. Confirm that:

- The header image renders.
- The website link opens `https://aigenmat.com`.
- The LinkedIn link opens the AI GenMat company page.
- All headings and lists display correctly.

## Troubleshooting

**The README does not appear:** Confirm that the repository is named exactly `.github`, its visibility is Public, and the file path is exactly `profile/README.md`.

**The header image is broken:** Confirm that the SVG is committed at `profile/assets/ai-genmat-header.svg`. The README image path is relative and case-sensitive: `./assets/ai-genmat-header.svg`.

**The repository was created under a personal account:** The `.github` repository must belong to the AI GenMat organization, not an individual account.

## Before publishing

The README uses AI GenMat's publicly presented company positioning and service areas. Review the wording and links once before committing. No employee details, internal project names, customer information, repository statistics, or unverified claims are included.

## Optional next step

After the README is live, select up to six repositories to pin on the organization's public profile. Pin only repositories that are ready to represent AI GenMat publicly. You can do this from the organization profile as an organization owner.

## Official GitHub documentation

- [Customizing your organization's profile](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile)
- [Your organization's profile](https://docs.github.com/en/account-and-profile/concepts/organization-profile)
