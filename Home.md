Numbers are one data type
Boolean is a second data type=light switch, it can only have two values.

Whitespace is used to structure code

** is used to create exponent

If you type 3 % 2 it will return 1, because 2 goes into 3 evenly once, with 1 left over.

String can contain letters, numbers, and symbols
Using apostrophe breaks the string, use a \ then ' example - \'
Each character in a string is assigned a number.  This number is called the index.
String methods let you perform specific tasks for strings

# Length - output 14
parrot = "Norwegian Blue"

print len(parrot)

# Lower Case - output norwegian blue
parrot = "Norwegian Blue"

print "Norwegian Blue".lower()

# Upper Case - output NORWEGIAN BLUE
parrot = "norwegian blue"

print "norwegian blue".upper()

# The str() method turns non-strings into strings - output 3.14
pi = 3.14
print str(pi)

# Dot Notation - output 27
# THE MINISTRY OF SILLY WALKS
# None

ministry = "The Ministry of Silly Walks"

print len(ministry)
print ministry.upper()

# Printing Variables - output Ping!
the_machine_goes = "Ping!"
print the_machine_goes

Combining strings together like "Life " + "of " + "Brian" is called concatenation

# String Concatenation - output Spam and eggs
print "Spam " + "and " + "eggs"

# Explicit String Conversion - output The value of pi is around 3.14
print "The value of pi is around " + str(3.14)

# String Formatting with %, Part 1 - output Let's not go to Camelot. 'Tis a silly place.
string_1 = "Camelot"
string_2 = "place"

print "Let's not go to %s. 'Tis a silly %s." % (string_1, string_2)

#String Formatting with %, Part 2 - output What is your name? Dillon
What is your quest? To be victorious
What is your favorite color? Blue
Ah, so your name is Dillon, your quest is To be victorious, and your favorite color is Blue.

name = raw_input("What is your name?")
quest = raw_input("What is your quest?")
color = raw_input("What is your favorite color?")

print "Ah, so your name is %s, your quest is %s, " \
"and your favorite color is %s." % (name, quest, color)

# Getting the Current Date and Time - output 2016-03-18 15:12:05.889016
from datetime import datetime

now = datetime.now()
print datetime.now()

# Extracting Information - output
2016
3
18
2016-03-18 15:16:25.930012

from datetime import datetime
now = datetime.now()

current_year = now.year
print now.year

current_month = now.month
print now.month

current_day = now.day
print now.day

print datetime.now()

# Hot Date - output 2016/3/18
from datetime import datetime
now = datetime.now()

current_year = now.year
current_month = now.month
current_day = now.day

print '%s/%s/%s' % (now.year, now.month, now.day)

# Pretty Time - output 15:22:13
from datetime import datetime
now = datetime.now()

current_hour = now.hour
current_minute = now.minute
current_second = now.second

print '%s:%s:%s' % (now.hour, now.minute, now.second)

# Grand Finale - output 3/18/2016 15:30:1
from datetime import datetime
now = datetime.now()

current_month = now.month
current_day = now.day
current_year = now.year
current_hour = now.hour
current_minute = now.minute
current_second = now.second

print '%s/%s/%s %s:%s:%s' % (now.month, now.day, now.year, now.hour, now.minute, now.second)

"""
     Boolean Operators
------------------------      
True and True is True
True and False is False
False and True is False
False and False is False

True or True is True
True or False is True
False or True is True
False or False is False

Not True is False
Not False is True

"""


