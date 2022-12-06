`pomu.app` has the ability to regularly fetch upcoming live streams for specific vtubers organizations using the Holodex API. If a upcoming livestream has a reservation up, `pomu.app` will then automatically add it to the submission queue. Fetching and enqueuing happens every hour at most, with waiting rooms at max 24 hours in the future being automatically enqueued.

# Settings on `pomu.app`

On the official production and development instance of `pomu.app`, the following VTuber organizations are setup to be automatically submitted to the queue:

- Hololive
- Nijisanji
- VShojo
- VOMS
- PRISM

Only livestreams tagged with the `singing` tag will be automatically enqueued, as these are livestreams which are most often marked unarchived.