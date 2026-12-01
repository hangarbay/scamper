# Tabby

**A keyboard-first, text-first web browser for the terminal** | *SCAMPER: Substitute browser-heavy browsing with a focused Charmbracelet TUI, then combine reading, search, and personal web workflows in one terminal interface.*

## Customer and problem
Developers, writers, and other keyboard-oriented computer users who spend much of their day in a terminal may find conventional browsers distracting or cumbersome for reading and lightweight research. They want to browse useful web content without switching contexts, while retaining control over navigation and what gets fetched. This is a hypothesis about a specific workflow, not evidence that users want to replace their everyday browser.

## The offer
Tabby is an open-source, Go-based terminal browser with a Charmbracelet interface. Users enter a URL or search query, read a clean text view with headings and links, navigate by keyboard, and keep tabs, history, bookmarks, and a read-later queue. The first release focuses on readable static pages, RSS feeds, and article extraction rather than attempting to reproduce a full graphical browser. Pages that require JavaScript, complex login flows, or rich interactions can be opened in the user's existing browser when needed.

The interface could use Bubble Tea for stateful navigation and Lip Gloss for layout and styling, with separate Go components for retrieval, HTML parsing, readable-content extraction, and persistent user data. Fetching should have sensible timeouts and size limits; the user should be able to see the destination before following links, and private or local network addresses should not be fetched by default. Do not store credentials or submit forms in the initial version.

## SCAMPER exploration
- **Substitute:** Replace the conventional browser window and mouse-driven browsing loop with a keyboard-first terminal interface for text-oriented tasks.
- **Combine:** Bring URL/search entry, readable article views, link navigation, tabs, history, bookmarks, and read-later into one focused workflow.
- **Adapt:** Borrow Charmbracelet's composable TUI patterns, command-palette navigation, and terminal-native interaction rather than imitating browser chrome.
- **Modify:** Minify the first version to static pages and feeds; magnify clarity with clean typography, visible link destinations, and fast keyboard search.
- **Put to another use:** Use the reader as a distraction-light research and reference tool, with saved pages available from the terminal.
- **Eliminate:** Remove visual clutter, autoplay, and unnecessary browser controls from the reading experience; do not promise support for every modern website.
- **Reverse/rearrange:** Start from the user's reading intent, such as a saved article or search, and make page chrome secondary; hand off to a regular browser only when richer interaction is necessary.

## First execution
Interview 8-12 developers and other terminal-heavy readers about specific recent occasions they switched to a browser, what they needed to do, and what made the current workflow frustrating. Build a small prototype that accepts a URL, retrieves a page safely, extracts its title, headings, readable text, and links, and presents these in a Bubble Tea interface. Test it against a varied sample of static articles, documentation pages, feed entries, malformed HTML, large responses, redirects, and pages that fail extraction. Ask interviewees to use it for a week on real reading tasks. Measure successful task completion, time to reach and follow relevant links, repeat use, and cases where they immediately needed a graphical browser. Continue only if users repeatedly choose it for a clear subset of browsing tasks; treat JavaScript support and authentication as separate investment decisions.

## Path to monetization
Keep the core reader open source to lower adoption friction and build trust. If individual users return regularly, test an optional paid sync service for bookmarks and read-later queues across machines, with a local-only mode remaining fully usable. Alternatively, explore team-managed curated reading lists for developer teams. Do not add tracking-based advertising; privacy and transparent fetching are part of the product's value proposition. Validate willingness to pay before building hosted infrastructure.

## Riskiest assumption to test
Will terminal-heavy users choose a text-first browser often enough to form a durable habit, despite site incompatibility and the convenience of their existing browsers? The key feasibility constraints are reliable readable-content extraction, secure handling of arbitrary URLs and redirects, and setting expectations about sites that need JavaScript or login.

## Validation status
**Unvalidated concept.** Charmbracelet provides Go libraries for terminal interfaces, but that does not establish demand for a terminal browser or guarantee compatibility with modern websites. Validate the reading workflow and site coverage with a prototype before investing in broad browser features or hosted sync.
