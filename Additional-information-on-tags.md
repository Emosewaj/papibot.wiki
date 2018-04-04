## Tags  
The nsfw commands `//danbooru`, `//e621`, `//gelbooru` and `//rule34` require tags as their argument.

Tags on these websites work by seperating them with spaces:  
`harpy feathers egg`  
`tag1 tag2 tag3`

If a tag contains spaces, replace them with underscores:  
`Papi_(Monster_Musume) harpy blue_hair`  
`tag1 tag2 tag3`

To exclude a tag, add a `-` in front of the tag:  
`harpy -egg blue_hair`  
`tag1 excludedTag tag2`

To specify whether the result should be safe, questionable or explicit, add this to your tags:  
`rating:safe` or `rating:questionable` or `rating:explicit`

## Blacklists  
Users and server admins can specify personal and server-wide blacklists. The blacklisted tags will automatically be added to any search and exclude pictures that have these tags. If a searched tag conflicts with either a user blacklist or a server blacklist, the search will be aborted and the user notified of the discrepancy.

Usage:  
`//blacklist add <tags>` will add one or more tags seperated by spaces to your blacklist, if they don't already exist on it.  
`//blacklist delete <tags>` will remove one or more tags seperated by spaces, if they exist on it.  
`//blacklist list` will show all your currently blacklisted tags.  
`//blacklist serverlist` will show all of the server's currently blacklisted tags.

The sub-commands `list` and `serverlist` do not take tags as arguments, only `add` and `delete` do.

The usage of `add` and `delete` applies to `//serverblacklist` as well.