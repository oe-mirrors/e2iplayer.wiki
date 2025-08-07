E2iplayer is basically a browser, that searches in html useful informations and links.
So it is very important to know how to read and search tags, text and urls in html pages.

Some users asked me to add a new host in balkan section that grabs movie streaming from site https://filmowood.com/.
I take this occasion to show how to build some parts of this new host.

1. **Renaming template**

I start from template shown in [previous page](https://github.com/maxbambi/e2iplayer/-/wikis/Adding-a-new-host-in-E2iplayer), renaming of occurrences of nameofhost and writing real urls. [hostfilmowood_v1.py](https://github.com/maxbambi/e2iplayer/-/wikis/uploads/70fad6ad12d5aa4454f310f676c04068/hostfilmowood_v1.py)

2. **Building main menu**

Tipical main menu of a movies website includes these options:

* Movies
* Tv series
* Popular
* Search
* Search History

so code for function listMainMenu could be this one. Labels are always written in _() to allow the use of localized strings.

```
 def listMainMenu(self, cItem):   
        printDBG('Filmowood.listMainMenu')
        MAIN_CAT_TAB = [{'category':'list_items',      'title': _('Movies') , 'url' : self.getFullUrl('/') },
                        {'category':'list_items',      'title': _('Popular'), 'url' : self.getFullUrl('/popularni-online-filmovi-sa-prevodom') },
                        {'category':'list_items',      'title': _('Series') , 'url': self.getFullUrl('/online-serije-sa-prevodom') }    ,
                        {'category':'search',          'title': _('Search'),    'search_item':True, },
                        {'category':'search_history',  'title': _('Search history'),     }] 
        self.listsTab(MAIN_CAT_TAB, cItem)  
```

![1_0_19_2197_5_13E_EEEE0000_0_0_0_20191112200552](https://github.com/user-attachments/assets/9fb3d7a8-fdfd-4bc2-91f5-147095bdf6ea)

3. **handleService function**

The function handleService routes execution of code during navigation in host.
In this example we have only two types of categories of items ("list_items", and "explore_item"), so it is quite simple to manage types.

```

 def handleService(self, index, refresh = 0, searchPattern = '', searchType = ''):
        printDBG('Filmowood.handleService start')
        
        CBaseHostClass.handleService(self, index, refresh, searchPattern, searchType)

        name     = self.currItem.get("name", '')
        category = self.currItem.get("category", '')
        
        printDBG( "handleService: >> name[%s], category[%s] " % (name, category) )
        self.currList = []
        
        #MAIN MENU
        if name == None:
            self.listMainMenu({'name':'category'})
        elif category == 'list_items':
            self.listItems(self.currItem)
        elif category == 'explore_item':
            self.exploreItems(self.currItem)       
        #SEARCH
        elif category in ["search", "search_next_page"]:
            cItem = dict(self.currItem)
            cItem.update({'search_item':False, 'name':'category'}) 
            self.listSearchResult(cItem, searchPattern, searchType)
        #HISTORIA SEARCH
        elif category == "search_history":
            self.listsHistory({'name':'history', 'category': 'search'}, 'desc', _("Type: "))
        else:
            printExc()
        
        CBaseHostClass.endHandleService(self, index, refresh)


```

After these changes source file has become [hostfilmowood_v2.py](https://github.com/maxbambi/e2iplayer/-/wikis/uploads/a0304f2c48258849cd1c04447d531f49/hostfilmowood_v2.py)

It is time to start to open and read web pages.
[Go on](https://github.com/maxbambi/e2iplayer/-/wikis/A-more-complex-example-of-host-:-building-item-lists-from-HTML-(2))




thx for this original Text to [Maxbambi](https://gitlab.com/maxbambi/e2iplayer/-/wikis/A-more-complex-example-of-host-:-building-item-lists-from-HTML)