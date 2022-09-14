# Editor guide

Thank you for helping to maintain the Underwater Hockey Tourist. This site helps people connect with clubs around the world and depends on everyone in the community contributing.

To sign in to PuckU first make a free GitHub account. Then look for the little "Sign in" link at the bottom of the menu/left panel. Once you are signed in, contact Tom or create an issue in this repo to get editor permission. You'll then start seeing the pencil edit icon (✎) around the site and buttons to add a place, club or pool at the bottom of each place page.

# Site structure

The site stores places, clubs and pools. A place represents a region of the world such as a country, state, city or metro area. Each place, club and pool (except for the special place for the entire world) has exactly one parent place. These parent relationships form a tree hierarchy of places. The "List all" view shows the hierarchy of all places, with their clubs and pools.

Places, clubs and pools have a unique short names that are useful for editors. Each place is displayed at the path `/tourist/place/<short name>`. Clubs and pools are only appear at their parent place.

Each place, club and pool may have some markdown displayed with it, see <https://www.markdownguide.org/basic-syntax/> for help. There is a preview of the markdown shown in the editor which you access by clicking the pencil edit icon (✎) that appears when signed in. The markdown for clubs can link to pools using a link with the form `[<pool name>](/tourist/page/<pool short name>)`.

When editing a **place** you need to add a **polygon** or box on the map representing a rough outline of the region. When editing a **pool** you need to add a **point** on the map showing the pool entrance. Clubs do not have any geometry.

# How to add a club

First find, creating if needed, the place representing the home region. Don't bother making a place for if there will be one club in it, instead put it in the next highest place in the hierarchy. For example, a club can be in the country/state/canton/province with a few other clubs instead of each in a page per town.

Next add each pool used by the club in that place. Finally add the club with a reference to the pools. The "Show Help" button when editing a club has hints but is not available in the interface used to add a club.

# As an editor, how can I help?

Check out the issue list in this GitHub repo to look for field reports you can incorporate into the site, then close the issue.

Browse through the "List all" view for places that you can update. Reach out to contacts asking them for updates.

Look at [the list of comments ](https://pucku.org/tourist/comments) for updates to incorporate into the site.

Thank you for helping to keep this site updated and valuable to the hockey community.
