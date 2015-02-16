#Changelog#

Here I go fixing, tuning and extending dotliquid in the way of my needs. So, I'll try to share what's the difference and sometimes the reason behind it. Hope it helps...

##StandardFilters##
###replace###
In this version, a filter like `replace '+', ' '` just returns all plus signs replaced with spaces with no exceptions.

In original source, the above filter causes an exception, because the first parameter, search string, is expected to be a regular expression. But, when I need to use single character symbol or punctuation, it causes some trouble. At least, I don't like those functions throw exceptions instead of doing something. 

###date###
Date accepts `'now'` and `'nowutc'` as input, and returns `DateTime.Now` or `DateTime.UtcNow`.

##Ruby Naming Convention##
Previously, a filter like `'ImageUrl'` was converted to `'ımage_url'`, not `'image_url'`. 

In some languages, like in Turkish, some common latin letters have different lower or upper cases than the common one. The problem I had with the 'I' letter, which becomes 'ı' instead of 'i'. So, I had to make the function ToLowerInvariant, to make filters more accessible. 
