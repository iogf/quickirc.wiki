Welcome to the qirc wiki!

For better understanding of qirc it is necessary to have knowledge of python untwisted framework.

Check https://github.com/iogf/untwisted

### IRC Events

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


### A basic example (funbot.py)

~~~python
from untwisted.network import xmap, Spin, core
from untwisted.iostd import CLOSE, LOAD, CONNECT, CONNECT_ERR, Stdout, Stdin, Client, lose
from untwisted.splits import Terminator, logcon
from untwisted.plugins.irc import Irc, send_cmd, send_msg
from socket import *

class FunBot(object):
    """ Bot class """
    def __init__(self, ip, port, nick, user, password, *chan_list):
        """ It sets up the bot instance. """
        sock = socket(AF_INET, SOCK_STREAM)

        # We have to wrap our socket with a Spin instance
        # in order to have our events issued when data comes
        # from the socket.
        con = Spin(sock)
        
        # This protocol is required by uxirc.irc protocol.
        # It spawns CONNECT.
        Client(con)

        # We use connect_ex since we do not want an exception.
        # Untwisted uses non blocking sockets.
        con.connect_ex((ip, port))

        # We save whatever we might need.
        self.nick      = nick
        self.user      = user
        self.password  = password
        self.chan_list = chan_list
        self.ip        = ip
        self.port      = port

        # It maps CONNECT to self.send_auth so
        # when our socket connects it sends NICK and USER info.
        xmap(con, CONNECT, self.send_auth)
        xmap(con, CONNECT_ERR, lambda con, err: lose(con))

    def send_auth(self, con):
        # It is what we use to send data. send_msg function uses
        # spin.dump function to dump commands.
        Stdin(con)

        # Shrug protocols requires Stdout that spawns LOAD
        # when data arrives. 
        Stdout(con)

        # This protocol spawns FOUND whenever it finds \r\n.
        Terminator(con)

        Irc(con)
        
        xmap(con, CLOSE, lambda con, err: lose(con))

        # Now, it basically means: when it '376' irc command is
        # issued by the server then calls self.auto_join.
        # We use auto_join to send the sequence of JOIN
        # commands in order to join channels.
        xmap(con, '376', self.auto_join)

        # Below the remaining stuff follows the same pattern.
        xmap(con, 'JOIN', self.on_join)
        xmap(con, 'PING', self.on_ping)
        xmap(con, 'PART', self.on_part)
        xmap(con, '376', self.on_376)
        xmap(con, 'NOTICE', self.on_notice)
        xmap(con, 'PRIVMSG', self.on_privmsg)
        xmap(con, '332', self.on_332)
        xmap(con, '001', self.on_001)
        xmap(con, '001', self.on_002)
        xmap(con, '003', self.on_003)
        xmap(con, '004', self.on_004)
        xmap(con, '333', self.on_333)
        xmap(con, '353', self.on_353)
        xmap(con, '366', self.on_366)
        xmap(con, '474', self.on_474)
        xmap(con, '302', self.on_302)


        send_cmd(con, 'NICK %s' % self.nick)
        send_cmd(con, 'USER %s' % self.user)
        send_msg(con, 'nickserv', 'identify %s' % self.password)

    def auto_join(self, con, *args):
        for ind in self.chan_list:
            send_cmd(con, 'JOIN %s' % ind)

    def on_ping(self, con, prefix, servaddr):
        # If we do not need pong we are disconnected.
        print 'on_ping', (prefix, servaddr)
        reply = 'PONG :%s\r\n' % servaddr
        send_cmd(con, reply)
        
    def on_join(self, con, nick, user, host, chan):
        print 'on_join\n', (nick, user, host, chan)

    def on_part(self, con, nick, user, host, chan):
        print 'on_part\n', (nick, user, host, chan)

    def on_privmsg(self, con, nick, user, host, target, msg):
        print 'on_privmsg\n', (nick, user, host, target, msg)

    def on_332(self, con, prefix, nick, chan, topic):
        print 'on_332\n', (prefix, nick, chan, topic)

    def on_302(self, con, prefix, nick, info):
        print 'on_302\n', (prefix, nick, info)

    def on_333(self, con, prefix, nick_a, chan,  nick_b, ident):
        print 'on_333\n', (prefix, nick_a, chan, nick_b, ident)

    def on_353(self, con, prefix, nick, mode, chan, peers):
        print 'on_353\n', (prefix, nick, mode, chan, peers)

    def on_366(self, con, prefix, nick, chan, msg):
        print 'on_366\n', (prefix, nick, chan, msg)

    def on_474(self, con, prefix, nick, chan, msg):
        print 'on_474\n', (prefix, nick, chan, msg)

    def on_376(self, con, prefix, nick, msg):
        print 'on_376\n', (prefix, nick, msg)

    def on_notice(self, con, prefix, nick, msg, *args):
        print 'on_notice\n', (prefix, nick, msg), args

    def on_001(self, con, prefix, nick, msg):
        print 'on_001\n', (prefix, nick, msg)

    def on_002(self, con, prefix, nick, msg):
        print 'on_002\n', (prefix, nick, msg)

    def on_003(self, con, prefix, nick, msg):
        print 'on_004\n', (prefix, nick, msg)

    def on_004(self, con, prefix, nick, *args):
        print 'on_004\n', (prefix, nick, args)
    
    def on_005(self, con, prefix, nick, *args):
        print 'on_005', (prefix, nick, args)

bot = FunBot('irc.freenode.com', 6667, 'Fourier1', 'kaus keus kius :kous', '', '##calculus')
core.gear.mainloop()
~~~

The lines below are responsible by doing the basic imports.

~~~python
from untwisted.network import xmap, Spin, core
from untwisted.iostd import CLOSE, LOAD, CONNECT, CONNECT_ERR, Stdout, Stdin, Client, lose
from untwisted.splits import Terminator, logcon
from untwisted.plugins.irc import Irc, send_cmd, send_msg
from socket import *
~~~

Notice the import:

~~~python
from untwisted.plugins.irc import Irc, send_cmd, send_msg

~~~

The Irc class is responsible by parsing the IRC server messages and turning these into events in the Spin instance of the server.

The constructor of the Funbot class takes arguments that are needed to instantiate the connection and a list of strings
that maps to the IRC channels to get in after the connection is stabilished and the MOTD is sent.

~~~python
    def __init__(self, ip, port, nick, user, password, *chan_list):
        """ It sets up the bot instance. """
        sock = socket(AF_INET, SOCK_STREAM)

        # We have to wrap our socket with a Spin instance
        # in order to have our events issued when data comes
        # from the socket.
        con = Spin(sock)
        
        # This protocol is required by uxirc.irc protocol.
        # It spawns CONNECT.
        Client(con)

        # We use connect_ex since we do not want an exception.
        # Untwisted uses non blocking sockets.
        con.connect_ex((ip, port))

        # We save whatever we might need.
        self.nick      = nick
        self.user      = user
        self.password  = password
        self.chan_list = chan_list
        self.ip        = ip
        self.port      = port

        # It maps CONNECT to self.send_auth so
        # when our socket connects it sends NICK and USER info.
        xmap(con, CONNECT, self.send_auth)
        xmap(con, CONNECT_ERR, lambda con, err: lose(con))
~~~

When the event CONNECT happens then the method of the class Funbot will be processed. Once it is processed
then the Stdin, Stdout, and Irc handles are installed in the Spin instance of the server. 

~~~python
    def send_auth(self, con):
        # It is what we use to send data. send_msg function uses
        # spin.dump function to dump commands.
        Stdin(con)

        # Shrug protocols requires Stdout that spawns LOAD
        # when data arrives. 
        Stdout(con)

        # This protocol spawns FOUND whenever it finds \r\n.
        Terminator(con)

        Irc(con)
        
        xmap(con, CLOSE, lambda con, err: lose(con))

        # Now, it basically means: when it '376' irc command is
        # issued by the server then calls self.auto_join.
        # We use auto_join to send the sequence of JOIN
        # commands in order to join channels.
        xmap(con, '376', self.auto_join)

        # Below the remaining stuff follows the same pattern.
        xmap(con, 'JOIN', self.on_join)
        xmap(con, 'PING', self.on_ping)
        xmap(con, 'PART', self.on_part)
        xmap(con, '376', self.on_376)
        xmap(con, 'NOTICE', self.on_notice)
        xmap(con, 'PRIVMSG', self.on_privmsg)
        xmap(con, '332', self.on_332)
        xmap(con, '001', self.on_001)
        xmap(con, '001', self.on_002)
        xmap(con, '003', self.on_003)
        xmap(con, '004', self.on_004)
        xmap(con, '333', self.on_333)
        xmap(con, '353', self.on_353)
        xmap(con, '366', self.on_366)
        xmap(con, '474', self.on_474)
        xmap(con, '302', self.on_302)


        send_cmd(con, 'NICK %s' % self.nick)
        send_cmd(con, 'USER %s' % self.user)
        send_msg(con, 'nickserv', 'identify %s' % self.password)
~~~

Notice the event 'PING' is mapped to the method self.on_ping.

~~~python
    def on_ping(self, con, prefix, servaddr):
        # If we do not need pong we are disconnected.
        print 'on_ping', (prefix, servaddr)
        reply = 'PONG :%s\r\n' % servaddr
        send_cmd(con, reply)

~~~

It is needed to reply to the server with a PONG otherwise the client gets disconnected.

The event '376' corresponds to the end of motd, whenn such an event occurs then the handle:

~~~python
    def auto_join(self, con, *args):
        for ind in self.chan_list:
            send_cmd(con, 'JOIN %s' % ind)
~~~

That sends the commands to get the user joined in the previous defined list of channels.

**Running funbot.py**

Once running the bot with.

~~~
python2 funbot.py
~~~

The output will be something similar to:

~~~
[tau@lambda irc]$ python2 -u funbot.py
on_notice
('tepper.freenode.net', '*', '*** Looking up your hostname...') ()
on_notice
('tepper.freenode.net', '*', '*** Checking Ident') ()
on_notice
('tepper.freenode.net', '*', '*** No Ident response') ()
on_notice
('tepper.freenode.net', '*', "*** Couldn't look up your hostname") ()
on_001
('tepper.freenode.net', 'Fourier1', 'Welcome to the freenode Internet Relay Chat Network Fourier1')
on_002
('tepper.freenode.net', 'Fourier1', 'Welcome to the freenode Internet Relay Chat Network Fourier1')
on_004
('tepper.freenode.net', 'Fourier1', 'This server was created Thu Jun 18 2015 at 19:57:19 UTC')
on_004
('tepper.freenode.net', 'Fourier1', ('tepper.freenode.net', 'ircd-seven-1.1.3', 'DOQRSZaghilopswz', 'CFILMPQSbcefgijklmnopqrstvz', 'bkloveqjfI'))
on_376
('tepper.freenode.net', 'Fourier1', 'End of /MOTD command.')
on_join
('Fourier1', '~kaus', '189.84.255.251', '##calculus')
on_332
('tepper.freenode.net', 'Fourier1', '##calculus', 'If you have a question, ask and be patient. | Sharing: http://mathb.in http://www.twiddla.com | Reference: http://mathworld.wolfram.com http://www.encyclopediaofmath.org http://www.proofwiki.org')
on_333
('tepper.freenode.net', 'Fourier1', '##calculus', 'Hafydd', '1441090725')
on_353
('tepper.freenode.net', 'Fourier1', '=', '##calculus', 'Fourier1 tau chaosflaws MKCoin WaffleZ stux|RC-only tumdedum dualbus minsky Hafydd')
on_366
('tepper.freenode.net', 'Fourier1', '##calculus', 'End of /NAMES list.')
on_notice
('NickServ', 'NickServ', 'services.') ('Fourier1', 'Insufficient parameters for \x02IDENTIFY\x02.')
on_notice
('NickServ', 'NickServ', 'services.') ('Fourier1', 'Syntax: IDENTIFY [nick] <password>')
on_ping (None, 'tepper.freenode.net')
on_ping (None, 'tepper.freenode.net')
on_ping (None, 'tepper.freenode.net')
on_ping (None, 'tepper.freenode.net')
on_ping (None, 'tepper.freenode.net')
on_ping (None, 'tepper.freenode.net')
~~~

IRC messages are turned into events that carry arguments. The arguments are passed to the handles in the exact order that they appear in the messages.


