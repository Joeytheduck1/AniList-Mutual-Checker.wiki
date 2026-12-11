# Version 2.4.2:
* The website and the userscript now link to AniManga Ranker in a shared "AniList tools" row at the bottom of the page
* The website explains why its Following and Followers totals can be lower than your profile sidebar: the AniList API hides private profiles from tools that aren't logged in. The Not Following Back and Fans lists are still correct

# Version 2.4.1:
* Fixed the userscript downloading your lists again on every visit instead of using the saved results

# Version 2.4.0:
A lot changed.
* New website hosted at https://joeytheduck1.github.io/AniList-Mutual-Checker/, styled to match AniManga Ranker. Nothing to install and no login
* Totals for Following, Followers, Mutual, Not Following Back and Fans, with a name filter
* Progress bar and time estimate while your lists download
* Results save in your browser for 7 days, with a Refresh button to check again sooner
* Share a link like https://joeytheduck1.github.io/AniList-Mutual-Checker/?user=NAME to check a user straight away
* Works on phones
* The website and the userscript now share one core file, so a fix to downloading or comparing applies to both
* The userscript is now installed from the website and updates automatically through Tampermonkey or Violentmonkey
* Added a note that Mutual Checker for AniList is not affiliated with AniList

# Version 2.3.0:
* Userscript that adds a Mutual Checker section to the Social tab of any AniList profile, under AniList's own Social section
* Counts show up straight away, worked out from AniList's own numbers. Nothing downloads until you click one
* Users are shown with AniList-style user cards
* One download gets both lists, and results are saved for up to 7 days as long as the profile's counts haven't changed
* Refresh button, "Check anyway" for lists AniList says are empty, and a progress message with a time estimate
* Fixed AniList's page mixing up the script's items with Forum Threads and Forum Comments

# Earlier versions:
* Floating-panel userscript: a "Mutuals" button in the bottom-right corner of AniList that opened a panel
* Chrome extension: a popup with a username box, three counts and the two lists (never published)
* Mutual_Checker.py: the original Python console script that printed both lists