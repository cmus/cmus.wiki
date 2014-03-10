This page is for listing third party patches for the [cmus source code](http://github.com/cmus/cmus).

* [Audioscrobbler/Last.fm](http://www.hci-matters.com/blog/2008/05/06/archives/40/) patch written by Frank Terbeck.
  * There are several reasons why this patch didn't make it into cmus:
    * it uses its own string and network handling functions
    * it uses threading (the original author of cmus wanted it in the main loop)
    * it was considered too large for the feature
    * the code style differs from the cmus style
  * There are now several [[status display programs]] that can scrobble excellently, so a revised patch would have to offer at least all features they have, for example:
    * multi-scrobbling
    * the lastest scrobbling protocol (2.0), particularly NowPlaying
    * good offline caching of scrobbles when the computer is offline