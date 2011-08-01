Example page JSON, from file data/pages/welcome-visitors
<pre>
{
    "title": "Welcome Visitors",
    "synopsys": "The first federated wiki page written and often first page viewed.",
    "story": [
        {
            "id": "7b56f22a4b9ee974",
            "type": "paragraph",
            "text": "Welcome to the federated wiki. This page was first drafted Sunday, June 26th, 2011, at [[indie-web-camp]]. You are welcome to copy this page to any server you own and revise its welcoming message as you see fit. You can assume this has happened many times already."
        }
    ]
}
</pre>

Issues

  * Page has a name but its in the filename, not in the JSON
  * Story has no identifier
  * Items use an id while pages have names. I suggest both have an id(uuid) and name.
  * Item.id could be a hash of the item content.
  * Story.id could be a hash of the Item.ids.
  * Page.trail = array of entries. entry = [Page.hash(all story ids), source URL]