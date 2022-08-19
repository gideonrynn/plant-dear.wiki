## Home Components
Centralized place for all of the components that will show up on the Home page if it is not loading.

# Recent Additions
Responsible for showing a specific set of the most recent plants that have come into the house. Ideally this will expand into a page that provides more stats on what has/hasn't been watered yet, it's state, etc, by order in which they arrived.

Further detail: I kept using non-state variables here because useContext seemed to futz with them getting updated when something changed. Don't really need to handle state here, just showing the most recent.

### Completed
* Once plant card is updated, use it here. Can map the individual cards, or keep that as a section. - done
* Move handleClick to plant card - done
* Keep in mind that spotlight was replicated from recent additions and share css. So if something is not working correctly, check out Spotlight and maybe PlantBlock until that gets cleaned up - done

# Spotlight
In an effort to build in appreciation for existing plants, show one plant per [insert increment] and allow user to click and be directed to it's plant page. Considering whether or not this should also map to it's own page, or if the built in plant details component is enough.

### Completed
* fix css, which is largely copied from Recent Additions. need to untangle it and keep it specific. - done
* update plant card to display what needs to be shown here. it has a lot of the same logic. - done
* utilize shared functions from date utils - done
* remove inactive plant status, only active is being passed in from the context on the home component - done