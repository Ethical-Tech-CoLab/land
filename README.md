# land

Standalone invitation landing pages for Ethical Tech CoLab events. Each invite is
a self-contained HTML file with its own styling and interactions, so it can be
shared at a dedicated URL without an app, build step, or package installation.
Pages introduce an event and link guests to its external RSVP or registration
page; this repository does not collect RSVPs.

## Invitation pages

| Invitation | Page URL | Source |
| --- | --- | --- |
| The Uncommon Room | https://ethical-tech-colab.github.io/land/uncommon-room.html | [uncommon-room.html](./uncommon-room.html) |

The Uncommon Room page includes an interactive envelope, event details, and an
**Accept Invitation** link to the event on Luma. It supports mouse, touch, and
keyboard interaction: open with Enter or Space on the envelope, and close with
Escape or the Close button. Event details appear half a second after the envelope
animation finishes; reduced-motion preferences skip the animation and delay.
The maroon RSVP button turns black on hover.

For email invitations, use the [static envelope image](https://ethical-tech-colab.github.io/land/assets/uncommon-room-email-envelope.png)
and link it to [the invitation page](https://ethical-tech-colab.github.io/land/uncommon-room.html)
so recipients can open the interactive version.

The invitation page also uses this image for Open Graph and X/Twitter large-image
social previews. Share the invitation page URL, rather than the PNG URL, to get a
clickable preview of the event. Social platforms cache previews, so an existing
preview may need to be refreshed using that platform's link-preview tools.

## Preview locally

Open [uncommon-room.html](./uncommon-room.html) directly in a modern browser.
All styling and scripts are inline; no local server or dependencies are required.
The envelope scales with viewport height so the opened card, event text, and RSVP
controls fit standard desktop and portrait-phone screens. Very short windows or
enlarged text can scroll rather than clipping the invitation.

## Publish with GitHub Pages

GitHub Pages is configured to publish the `main` branch from `/ (root)`.
Changes become live after they are committed, pushed, and successfully deployed.
To enable Pages for a fork or reconfigure this repository:

1. Commit and push the invitation files and this README to the repository's
   `main` branch.
2. In [the repository's Pages settings](https://github.com/Ethical-Tech-CoLab/land/settings/pages),
   choose **Deploy from a branch** as the source.
3. Select **main** and **/ (root)**, then save.
4. Wait for the Pages deployment to finish successfully, then open the page URL
   listed above.

No custom domain or build workflow is required. Later updates pushed to `main`
will be published by GitHub Pages.

## Create another invite

1. Copy [uncommon-room.html](./uncommon-room.html) to a new, descriptive filename
   at the repository root, for example `your-event.html`.
2. Update the document title, description, invitation text, event name, date,
   time, location, hosts, and RSVP link. Adjust the colors and styling as needed.
3. Keep the HTML, CSS, and JavaScript self-contained so the invite remains usable
   as a standalone file.
4. Preview the page on desktop and mobile. Check that the opened invitation fits
   the viewport without clipping text, and verify opening, closing, keyboard
   interaction, and the RSVP destination.
5. Add it to the table above with its source link and URL:
   `https://ethical-tech-colab.github.io/land/your-event.html`.
6. Commit and push it to `main` to publish.

These are public landing pages, not access-controlled invitations. Do not put
secrets, private attendee lists, or other confidential information in the files.
