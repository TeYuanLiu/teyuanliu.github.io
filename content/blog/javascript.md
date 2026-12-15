+++
title = "JavaScript"
date = 2026-01-31
updated = 2026-12-15
+++

JavaScript was created as a browser-only language to integrate with HTML/CSS, but nowadays it is used on various devices.
<!-- more -->

## JavaScript in browser

JavaScript in browser is configured to be safe to the users. Therefore, it cannot do the following.

-   Access kernel functions.
-   Know the existence of other browser tabs unless one tab uses JavaScript to open another one.
-   Request data from a server with different origin unless configured.

## Directory and file naming

We use kebab-case for both directory and JavaScript file naming.

## JavaScript Object Notation (JSON)

JSON is the native data format for JavaScript.

We use camelCase for JSON field names because of its consistency with JavaScript variable names.

## Execution flow

1.  The JavaScript engine reads, parses, and compiles the script into machine code.
1.  The engine executes the machine code.

## Memory management

## Dependency management

## Response time optimization

-   Code pruning
    -   Optimize the code bundle by removing dead code that will never get executed.
-   Code splitting
    -   Split the bundle into multiple smaller bundles for efficient loading.
-   Dynamic code imports
    -   Load  bundles dynamically based on the user action to optimize the initial loading time.
-   Compression
    -   Compress files and minimize data size before transmission to reduce network load.
-   Priority-based loading
    -   Prioritize essential contents that are visible above the fold for a better user experience.
-   Pre-fetching
    -   Proactively fetch and cache resources that are likely to be needed soon.

## References

-   [JavaScript info](https://javascript.info)
