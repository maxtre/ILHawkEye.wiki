# Haxball
[Haxball](https://www.haxball.com/) is a realtime multiplayer browser-game that plays like a mix between football and air-hockey. First released in December 2010, it had an increasing Italian community until about 2015.

# Tournaments and controversies
The [first competitive tournament](https://play.eslgaming.com/archive/esl-europe/it/haxball/4on4/campionato/) for Italian teams dates back to Autumn 2011. It was run under the auspices of [ESL](https://play.eslgaming.com/italy), which safeguards from some kind of cheating. Indeed, easy access and dynamics (you move with arrows and kick the ball with X) are strong points of Haxball and main factors of its success. But they also make life easy for crooked players, which
* can effortlessly ask stronger players to play for them instead of some team mate ("usage of fake players"); or
* can, almost effortlessly, use some sort of macros ("usage of forbidden assistance") in order to produce faster kicks, which allows people to win tackles with opponents and to trick against the wall skyrocketing the ball.

Accusation of these misconduct were routine discussions, and made the climate somehow toxic. This grew even more after the launch of non-ESL leagues, among which [Italian League Haxball ("ILH")](https://ilhaxball.forumfree.it/) emerged.

# ILHawkEye
My tool fits in this scenario. Inspired by the now-extinct [Serbian Haxballerz](http://shaxball.com/) league tool, ILHawkEye was coded in Python 2.7 with Tkinter. Full code cannot be shared for obvious reasons.<br>
After a successful test in Summer 2017, [it was established as mandatory](https://ilhaxball.forumfree.it/?t=74733720) starting from Season 15 (Autumn 2017) of ILH. Every player is asked to have ILHawkEye on while playing an official match.

### Login and logout
![](http://maxtre.altervista.org/ilhawkeye/home.png)<br>
Players are required to [sign up to ILH site](http://ilhax.altervista.org/register) in advance. When the match is about to start, they should log in via ILHawkEye using the same credentials (the auto-filler is based on last login). Before doing that, they can check the [FAQs](http://maxtre.altervista.org/ilhawkeye/faq.png), where there's a brief description of what the program will or will not do. When the match is over, the player is allowed to logout. Doing that, collected data are sent to ILH Admin Team, which can check them via a handy table.<br>
![](http://maxtre.altervista.org/ilhawkeye/data.png)

### Player's identiy
IPs of logged-in players are stored, with last digits hidden (for admins too!) for privacy reasons. A simple query helps the admins finding two users which happen to send similar IPs (even in different matchdays). It's up to them to examine in depth on a case-by-case basis and decide if evedencies are enough for the accusation of "faking players".<br>
In order to ensure the logged-in player is the one who's actually playing the match, low-quality screenshots are taken during the match. Admins can find them with a query based on player's nickname or (see the table pic) by clicking the hours of collected data. Sent screenshots are also saved in a specific subfolder on player's computer, who can indeed check all of them.

### Forbidden programs
The list of running programs are also stored. Programs within a black list of forbidden programs (which is set and can be changed by the ILH Admin Team) are highlighted in the table. Using any of these programs definitely break the "usage of forbidden assistance" rule.<br>
A simple query helps the admins finding two users which happen to share a nice amount of programs. This might be because of using the same computer (which is a possible evidence for the "faking players" accusation), but it should obviously not be a decisive proof. On the other hand, one could play for two different teams by playing on two different computers (or from the same computer, just with two different accounts) and this query would give no help at all - but the IP check might.

# Downfall of Haxball and ILH
Unfortunately enough, ILHawkEye came when Haxball popularity was already on the wane, in Italy at least. After Season 16 (Spring 2018), ILH went on summer break and never came back. This also ended the experience of ILHawkEye. Probably forever.<br>
Indeed, even if ILH might be a thing again in the next future, ILHawkEye might not. The introduction of [/kick_ratelimit](https://blog.haxball.com/2019/07/29/update.html) as an in-game feature will probably be enough to restrict the usage of macros etc, which was probably the main problem of unfair players. Faking players should be easy to do if no controls take place, but specific tools should be enough to detect them. I mean, it's unlikely that there will be the need to have a comprehensive program with IP checks and screenshots for every single player.<br>
But I still keep the source code and all things up as a souvenir of the fun I had coding ILHawkEye and seeing its usage. And yeah, in the end, who knows it could still be useful?