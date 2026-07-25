# My Bookmarks 🔖

A personal collection of top articles, developer resources, social discussions, and news findings. 

All bookmarks are automatically curated and accessible at **[bookmarks.sunfree.app](https://bookmarks.sunfree.app/)**.

---

## 🚀 Features

* **Public Web Feed**: Browse recent bookmarks by topic or date at [bookmarks.sunfree.app](https://bookmarks.sunfree.app/).
* **Tag-Based Categorization**: Organized with tags like `ai`, `tech`, `postal`, `ecommerce`, `social`, and more for quick filtering.
* **RSS Feed Support**: Subscribe via [RSS](https://bookmarks.sunfree.app/rss.xml) to get updates automatically in your favorite feed reader.
* **API / Automation Ready**: Designed to support programmatic bookmark management and issue posting.

---

## 🛠️ API & Automated Posting

This repository supports programmatic issue creation (e.g., submitting new links or resource suggestions via scripts).

### Creating Issues via GitHub API

To post an issue programmatically, use your GitHub Fine-Grained Personal Access Token with **Issues (Read & Write)** permissions:

```bash
curl -X POST \
  -H "Accept: application/vnd.github+json" \
  -H "Authorization: Bearer YOUR_PERSONAL_ACCESS_TOKEN" \
  -H "X-GitHub-Api-Version: 2022-11-28" \
  [https://api.github.com/repos/paulinnewyork/my-bookmarks/issues](https://api.github.com/repos/paulinnewyork/my-bookmarks/issues) \
  -d '{
    "title": "New Bookmark: Resource Title",
    "body": "URL: [https://example.com](https://example.com)\nTags: tech, ai\nDescription: Short summary of the resource."
  }'
