# Editor Visual System

PGXCoreEditor provides shared Slate styles, semantic colors and reusable widgets
for PGX inspectors.

The visual layer aims to make state and actions consistent across panels:

- semantic status colors rather than panel-specific magic values;
- common headers, badges, tables, empty states and footer patterns;
- explicit loading, unavailable and error states;
- controls placed beside the status or item they modify.

This is an editor presentation system. It does not participate in packaged
runtime behavior and should not be used as the source of system truth.
