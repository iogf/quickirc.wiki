The server messages follow a defined pattern, these messages transmit events whose purpose is notifying the client of 
random happenings and replying to the client's actions. When an user sends a command like:

~~~
JOIN #channel
~~~

The server will send back a message that notifies the user of it joining the channel or not.

Consider the following messages sent by an irc server through a Spin instance.

~~~
irc.server.name WHOIS foo
irc.server.name 311 bar foo ~Ident name-B21D62.lolhat.com :Foo Jenkins
irc.server.name 319 bar foo :+#foobar @#kekelar %#scripting
irc.server.name 312 bar foo irc.server.name :Server Description
irc.server.name 307 bar foo :has identified for this nick
irc.server.name 335 bar foo :is a Bot on name 
irc.server.name 671 bar foo :is using a Secure Connection
irc.server.name 318 bar foo :End of /WHOIS list.
~~~

The IRC server messages are parsed by untwisted irc plugin then turned into string events. The events occur in the Spin
instance of the server connection. In the examplle above, there would occur the events '311', '319', '307', '335', '671', '318'.
