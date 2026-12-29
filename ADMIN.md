# Community setup and rollback

Review these steps with an organization owner. Keep the welcome and pinned texts under `drafts/` unpublished until the owner approves each message.

## Configure the source repository

Repository Discussions are enabled on [memoarchitect/community](https://github.com/memoarchitect/community/discussions). Check **Settings → General → Features → Discussions** if the tab is absent. A maintainer with the appropriate permissions can select the pencil next to **Categories** on the Discussions tab. Edit the existing categories in place and add the two missing categories. GitHub’s public GraphQL mutation list had no operation for creating categories when this setup was checked.

| Category | Format | Action |
| --- | --- | --- |
| Announcements | Announcement | Keep |
| General | Open-ended discussion | Keep |
| Questions & Answers | Q&A | Rename Q&A |
| Ideas & Feature Requests | Open-ended discussion | Rename Ideas |
| Architecture & Methodology | Open-ended discussion | Create |
| Blog Discussions | Open-ended discussion | Create and reserve for Giscus |
| Show and Tell | Open-ended discussion | Adjust capitalization |
| Community Polls | Polls | Rename Polls |

Read the actual slugs after renaming. If they differ, change the links in `community.html` of the website repository and the matching filenames under `.github/DISCUSSION_TEMPLATE/`. Verify that **Ask a question** opens a Q&A form and **Share an idea** opens an open-ended form. Preserve existing discussions. Use Issues for reproducible defects and agreed implementation work.

## Connect the organization after approval

At [organization settings](https://github.com/organizations/memoarchitect/settings/profile), open **Settings → General → Discussions**. Record the current source. Enable organization discussions, choose **memoarchitect/community** as the source, and save. Confirm [the organization tab](https://github.com/orgs/memoarchitect/discussions) lists these categories. Existing product discussions stay in their repositories. A source change does not move threads.

## Enable article comments

1. Install [Giscus](https://github.com/apps/giscus) for **only** the community repository. Review its requested permissions with the owner.
2. Retrieve the IDs with an authenticated GitHub CLI.

```sh
gh api graphql -f query='{repository(owner:"memoarchitect",name:"community"){id discussionCategories(first:50){nodes{name id slug}}}}'
```

3. Confirm that the repository ID matches the blog’s `docs/assets/community.js`. Put the ID for **Blog Discussions** in the blog's `zensical.toml` under `project.extra.giscus_category_id`. Never use the ID of a different category as a temporary substitute.
4. Verify a published article loads a single Giscus frame. Switch themes, change the article title without changing its slug, and check that the same thread appears. Confirm the home page has no widget. Do not send a test message without permission.

## Publish and roll back

The review workflow builds without deploying. After production approval configure **Settings → Pages → Source → GitHub Actions** on blog and community. Keep custom domain fields empty. Review the github-pages environment rules and approve the main builds. Check /community/, /blog/, the issue links, all eight categories and the RSS feed before merging website navigation and organization defaults.

To roll back a page, revert its merge and run the previous Pages workflow. To disable comments clear the blog category ID and rebuild. To roll back organization integration restore the recorded discussion source with owner approval. Keep the repository, history and conversations. Do not change DNS.

[Organization settings guide](https://docs.github.com/en/organizations/managing-organization-settings/enabling-or-disabling-github-discussions-for-your-organization) · [Giscus setup](https://giscus.app/)
