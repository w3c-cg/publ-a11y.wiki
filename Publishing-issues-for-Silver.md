This document provides a general description of issues both current and future that impact on digital publishing accessibility and that may be useful to consider in the design and requirements for the W3C Silver accessibility guidelines release.

## 1. URL-based conformance

The current accessibility guidelines use the URL as the unit of conformance. This approach is problematic both for web publications and epub, as content is typically spread across multiple pages, each with its own URL. The entire publication needs to conform, not just individual pages in isolation.

## 2. Third-party content

How to handle third-party content that is not controlled by the author is another open problem. While the current accessibility guidelines allows regions to be excluded from conformance reporting, third-party content is often critical to the reading and understanding of a publication (e.g., open textbooks). The author is not always going to be aware when such included content is changed or what impact it will have.

## 3. User Interface

A web publication will have to work as regular web content to account for user agents that don't support reading enhancements. But implementing a web interface will potentially clutter the user experience for user agents that also support enhanced reading functionality (e.g., navigation).

## 4. Accessibility Metadata

The inclusion of accessibility metadata in web publications is an important device in helping discover their usability. Although WCAG 2.1 will introduce such metadata as an optional reporting feature, by the time of Silver this metadata is expected to be in use and supported by vendors in the epub ecosystem. Although metadata may not technically make the content itself accessible, users could benefit from a less narrow view of accessibility.

## 5. Media Overlays

With the demise of SMIL, a means of providing synchronous audio and text playback is necessary (i.e., the ability to have prerecorded audio played back at the same time as text is highlighted). There are more than just the technical challenges of expressing the synchronization points, though. Navigation and features such as navigation skippability and escapability need to be defined to improve this kind of reading experience, and best practices need to be codified.

