WebTorrent

While researching some alternatives to YouTube (and other Google services), I came across BitChute, which uses somethng called 'WebTorrent' to decentralise content. There's a very good chance that WebTorrent would become a common Web 2.0 technology, as there are a multitude of ways WebTorrent could be solve the problems facing developers who want to release alternatives to the mainstream services like YouTube and FaceBook. For example, having the distributed content storage and sharing should reduce the demands on the service providers, and for the users make it much harder to censor content.


BitTorrent
I guess a good place to start would be an overview of torrenting. It's a technology or communications method that was big early last decade, but never quite took off. Chances are you've never heard of the most popular torrenting sites.

The selling point is that it's peer-to-peer, and therefore a distributed way of hosting a network's content. Although it might require one or more authoritive server(s) for bootstrapping, it isn't based on the client/server model. The authoritive server is known as a 'tracker' and it provides a metadata file.


How the Browser-Based Technology Works
Uses a JavaScript file webtorrent.min.js. Also uses WebRTC, so WebTorrent could be seen as an extension of that with trackers being used to bootstrap the P2P network.


The only real disadvantage is the client can only be peered with other WebRTC peers.

WebTorrent uses the TCP listener feature to create a 'peer' namespace with variables that are used for establishing P2P links. You'll find this in the Peer.js file on GitHub.


Brower-Based Client
The only dependency here is the webtorrent.min.js file. Here I've cleaned up the demo page and its source code.

As we can see, a torrent address must be supplied for this to work and for the client to find tracker. The format used in the WebTorrent examples are 'magnet:' links. This is provided to the WebTorrent code as the torrentId variable.

Initialise torrent:


After that there is the function onTorrent (torrent), which contains the code to be executed when the browser is peered and the torrent actually is initiated.
Ignoring the 'log' parts of the code that print the torrenting status, we can see that very little code is actually required for this to work.



From this we can extract the core parts of the script that aren't related to the log messages to get a better idea of how the torrenting works:



First a new instance of WebTorrent() is declared as the 'client'. Just in case the torrent session fails, 'client.on('error', function(err))' is added to remove the client and clean the browser memory.

Next we have an event listener for the download entry field and button, so when the Download button is clicked the contents of the text box is set as variable torrentId.
The following line seens to initialise the instance of WebTorrent using the client.add API call. To this, torrentId and onTorrent are passed - the latter variable is returned by function onTorrent().
client.add(torrentId, onTorrent)

The onTorrent() function waits for a completion message from torrent.on, and each file received is pushed into the page's 'mediacontainer' element.

To this I've added 'Stop' and 'Pause' controls, but adding buttons and event handlers that call the following functions:
function pauseServer(torrent) { torrent.pause() }
function stopServer(torrent) { client.destroy() }

The torrent.pause() function stops the client from adding further connections, while client.destroy() removes the current instance of the WebTorrent client.


The Server Component
For WebTorrent to actually work for social networking and video publishing, the Web application would also require a server component to stream files to requesting peers.

In my code, I'll add another two variables at the top of the JavaScript section.
var client2 = new WebTorrent()
var magnetURI = 'magnet: ...'

The first creates an additional instance of the WebTorrent client, just in case the server requires it. After that, the magnetURI determines the local server address.

And we need to start the second instance of WebTorrent.

client.add(magnetURI, function (torrent)
{
var server = torrent.createServer()
server.listen(43020)
// access individual files at http://localhost:<port>/<index>
server.close()
client.destroy()
})

Turns out you can only declare one instance of WebTorrent, as the whole thing stops working if there are two. It works better if another client is added to the current WebTorrent instance.

## References
BAQUERO, R. D. 2017. BTorrent. [WWW]. [https://btorrent.xyz/](https://btorrent.xyz/). (1st September 2017).

			
BAQUERO, R. D. 2017. webtorrent. _GitHub_. [CODE]. [https://github.com/webtorrent/webtorrent](https://github.com/webtorrent/webtorrent). (1st September 2017).

			
TORRENTFREAK. 2017. Top 10 Most Popular Torrent Sites of 2017. [WWW]. [https://torrentfreak.com/top-10-most-popular-torrent-sites-of-2017-170107/](https://torrentfreak.com/top-10-most-popular-torrent-sites-of-2017-170107/)(1st September 2017).


WEBTORRENT.IO. 2017. WebTorrent Documentation. _webtorrent.io_. [WWW].  [https://webtorrent.io/docs](https://webtorrent.io/docs) . (1st September 2017).