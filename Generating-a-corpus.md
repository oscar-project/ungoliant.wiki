# Gather a CommonCrawl dump.

1. Choose a CommonCrawl release [here](https://commoncrawl.org/connect/blog/), usually named **MONTH YEAR crawl archive now available**
2. On the release post, download the `wet.paths.gz` file. This contains paths to the shards. Ungoliant internally contains the baseurl, which will be added at runtime.
3. Decompress: `gzip -d wet.paths.gz wet_files`
3. Run `ungoliant download wet.paths`. This should take a while depending on your connection (days). Be sure to have the required disk size (~8To). 

    **Note:** If you need a smaller CC dump, remove some lines from the `wet.paths` file. Ex: `head -n 200 wet.paths > wet_tiny.paths`.

4. Fetch fastText's language identification binary [here](https://fasttext.cc/docs/en/language-identification.html), named `lid.176.bin`
5. _(Optional:)_ Fetch a copy of the [UT1 Blocklist](https://dsi.ut-capitole.fr/blacklists/) and decompress it.
6. Run `ungoliant pipeline <src> <dst> --lid-path <path_to_lid> --blocklist-path <path_to_blocklist_folder>`. This should take a while (~2.5days on a 64 Thread HPC for 64k shards)

    **Note**: blocklist folder is **not** `adult`, but rather `blacklists`.

Now you should have a corpus generated in the `dst` folder!

Head on the `oscar-tools` documentation for other operations that might help corpus distribution. (TODO)