E2iplayer is basically a browser, that searches in html useful informations and links.
So it is very important to know how to read and search tags, text and urls in html pages.

Some users asked me to add a new host in balkan section that grabs movie streaming from site https://filmowood.com/.
I take this occasion to show how to build some parts of this new host.

1. **Renaming template**

I start from template shown in [previous page](https://github.com/oe-mirrors/e2iplayer/wiki/Adding-a-new-host-in-E2iplayer), renaming of occurrences of nameofhost and writing real urls. 🔗[hostfilmowood_v1.py](https://gitlab.com/maxbambi/e2iplayer/-/wikis/uploads/70fad6ad12d5aa4454f310f676c04068/hostfilmowood_v1.py)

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

After these changes source file has become 🔗[hostfilmowood_v2.py](https://github.com/maxbambi/e2iplayer/-/wikis/uploads/a0304f2c48258849cd1c04447d531f49/hostfilmowood_v2.py)

It is time to start to open and read web pages.

4. **listItems function**

This is the first function where we read the content of a web page. So let's get url from current item

```
 def listItems (self, cItem):
        printDBG('Filmowood.listItems')
        url = cItem['url']
                        
        sts, data = self.getPage(url)
                        
        if not sts:
            return
        
        #go on
        printDBG(data)

```
`sts` return True or False according to the status code of http connection (200, 403 and so on): in most cases we should stop the function when sts is False.

If sts is True execution goes on and html page is written in log. The source of page is visible in 🔗[this HTML file](https://gitlab.com/maxbambi/e2iplayer/-/wikis/uploads/2bb1c466397db8f7cda20044113939b0/main_page_filmowood.html)

Pages are often rich of text, but we are interesting only in movies: titles, descriptions, urls of them and urls of images.
By viewing html in an editor, we can realize that movies infos are placed between these two tags:
`<div id="container" class="with_teaser">` and `<div class="nav-previous alignleft">`

This function cuts the useful part of page.
```
tmp = self.cm.ph.getDataBeetwenMarkers(data, '<div id="container" class="with_teaser">' , '<div class="nav-previous alignleft">', False)[1]
```
If you are afraid that a minor change or an added space causes text not to be found, there is a possibility to pass to function `getDataBeetwenMarkers` a triple of strings instead an only one. `('<div','>','container')` searches all  tags with string 'container' in itself. This second version is more stable to changes, even if it can accept wrong tags.

Now 'tmp' contains all useful text about movies. Reading the content of this variable, we can see that every movie section starts with an `<a >` tag and ends with its closure `</a>`

```
<a href="https://filmowood.com/online-filmovi-sa-prevodom/falling-inn-love/" id="post-21076"    target="_blank"
class="movie gte0 gte1 gte2 gte3 gte4 gte5 gte6 gte7 gte8 gte9">
<div class="cover">
<div class="poster">
<img src="https://filmowood.com/wp-content/uploads/2019/09/MV5BNWE1NmMzNjUtMDc3NS00ZjBlLTllMTktZTVkMWQzZGVlYzdhXkEyXkFqcGdeQXVyMTkxNjUyNQ@@._V1_SY1000_CR006751000_AL_-180x270.jpg" class="attachment-thumbnail size-thumbnail wp-post-image" alt="" sizes="(max-width: 767px) 89vw, (max-width: 1000px) 54vw, (max-width: 1071px) 543px, 580px" />        </div>
<strong class="title">
<span class="poster-name" data-t-item-title="">Falling Inn Love 2019</span>
</strong>
</div>
</a><!-- #post -->                                
<a href="https://filmowood.com/online-filmovi-sa-prevodom/paper-year/" id="post-21061"    target="_blank"
class="movie gte0 gte1 gte2 gte3 gte4 gte5 gte6 gte7 gte8 gte9">
<div class="cover">
<div class="poster">
<img src="https://filmowood.com/wp-content/uploads/2019/09/Paper-Year_46a0cecf-38b4-4b9d-af3f-b323a7acc02d_lg-180x270.jpg" class="attachment-thumbnail size-thumbnail wp-post-image" alt="" sizes="(max-width: 767px) 89vw, (max-width: 1000px) 54vw, (max-width: 1071px) 543px, 580px" />        </div>
<strong class="title">
<span class="poster-name" data-t-item-title="">Paper Year 2019</span>
</strong>
</div>
</a><!-- #post -->    
```

So we can select every single movie with this function

```
movies = self.cm.ph.getAllItemsBeetwenMarkers(tmp,'<a','</a>')
```

Now using a for cycle we can analyse every string in array named `movies` and grab informations and urls

```
 for m in movies:
            title = self.cleanHtmlStr(m)
            url = self.cm.ph.getSearchGroups(m, "href=['\"]([^'^\"]+?)['\"]")[0]
            icon = self.cm.ph.getSearchGroups(m, "src=['\"]([^'^\"]+?)['\"]")[0]
            params = {'category':'explore_item','title':title, 'icon': icon , 'url': url}
            printDBG(str(params))
            self.addDir(params)
```

This is the result of code in GUI:
![1_0_19_2197_5_13E_EEEE0000_0_0_0_20191112204614](https://github.com/user-attachments/assets/038b719f-6ad3-40db-9b2d-7a83d3430e42)

Next step: movie page

5. **exploreItem function**

Now it's time to find direct urls of streaming of a movie. So let's analyse html content of a single page of a movie, starting from url obtained from main page.
First part of function is similar to listItem function

```
def exploreItems (self, cItem):
        printDBG('Filmowood.exploreItem %s' % cItem)
        url = cItem['url']
                        
        sts, data = self.getPage(url)
                        
        if not sts:
            return
```

The content of a movie page it is similar to 🔗[this one](https://gitlab.com/maxbambi/e2iplayer/-/wikis/uploads/647cd946239aa83cce2eae565a9f31c1/movie_page_filmowood.html) .
Let's search for links.
In this case it is simple, because page presents an embedded frame with not obfuscated informations

```
<iframe src="https://onlystream.tv/e/6pvw6ticrzlg/" scrolling="no" frameborder="0" width="100%" height="545" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true" style="text-align: center;margin-top: 24px;box-shadow: 0px 0px 10px #fff8f8;    max-width: 970px;"></iframe>
```
Using ph library I can get url
```
frames = self.cm.ph.getAllItemsBeetwenMarkers(data,'<iframe','</iframe>') 
        for f in frames:
            url = self.cm.ph.getSearchGroups(f, "src=['\"]([^'^\"]+?)['\"]")[0]    
            printDBG("found url %s" % url)
```
After reboot and execution, I can check log and see found url. Ops, urls are two!
But with an if statement, I can simply select good url from false one

```
found url https://onlystream.tv/e/6pvw6ticrzlg/
found url https://www.facebook.com/plugins/share_button.php?href=https://filmowood.com/online-filmovi-sa-prevodom/falling-inn-love/&layout=button_count&size=large&mobile_iframe=true&appId=131949020287634&width=106&height=28
```

So the final version of function is:

```
    def exploreItems (self, cItem):
        printDBG('Filmowood.exploreItem %s' % cItem)
        url = cItem['url']
                        
        sts, data = self.getPage(url)
                        
        if not sts:
            return
        
        frames = self.cm.ph.getAllItemsBeetwenMarkers(data,'<iframe','</iframe>') 
        for f in frames:
            url = self.cm.ph.getSearchGroups(f, "src=['\"]([^'^\"]+?)['\"]")[0]    
            printDBG("found url %s" % url)
            
            if not ('facebook' in url):
                params = MergeDicts(cItem, {'url': url})
                printDBG(str(params))
                self.addVideo(params)
```
and the result in menu
![1_0_19_2197_5_13E_EEEE0000_0_0_0_20191113105038](https://github.com/user-attachments/assets/47e8ee57-292b-43df-a4dc-2478e8108769)

Now we are eager to press OK on the item and see if video starts, but a message stops our ambitions "No valid links"
![1_0_19_2197_5_13E_EEEE0000_0_0_0_20191113105452](https://github.com/user-attachments/assets/2f378cf4-c3f7-4494-9afa-90ba66178b4a)

6. **Listing Seasons and episodes**

In previous section, we worked on movie pages, with a single video to show (coming from one or more servers).

Now I would like to manage all seasons and episodes of a tv series.
In our example website, let's open series section https://filmowood.com/online-serije-sa-prevodom/ and select a series.
The content in similat to 🔗[this attached page](https://gitlab.com/maxbambi/e2iplayer/-/wikis/uploads/284c425237b702df233b8c06a75e275e/series_page_filmowood.html)

Looking for text (e.g words of titles of episodes), we can realize that all infos of seasons and episodes are between `<div class="seasons">` and a tag `<script>`. So with this function we can get useful part of text.

```
      tmp_seasons = self.cm.ph.getDataBeetwenMarkers(data, '<div class="seasons">' , '<script', False)[1]
```

But we have only built a single exploreItem function, so an if condition is needed to select movies and series.

```
      if tmp_seasons:
            # it is a series
            # do something for series....
            # .......
      else:
            # it is a movie 
            frames = self.cm.ph.getAllItemsBeetwenMarkers(data,'<iframe','</iframe>') 
            for f in frames:
                url = self.cm.ph.getSearchGroups(f, "src=['\"]([^'^\"]+?)['\"]")[0]    
                printDBG("found url %s" % url)

                if not ('facebook' in url):
                    params = MergeDicts(cItem, {'url': url})
                    printDBG(str(params))
                    self.addVideo(params)
```

Reading cut text, we can found a `<dt>` tag to mark seasons and a `<dd>` tag to mark episodes

```
<dt>Sezona 1</dt>
<dd class="without_torrents loaded" data-path="/tv/29757-hannibal/season/3">
<div class="episode with_torrents">
<div class="info">
<div class="title" style="    border: 0;border-top: 1px solid #dbdcde;border-bottom: 1px solid #fff; width: 100% ">
Epizoda 1 : The Name of the Game                                                            <span class="air-date"></span>
</div>
</div>
<div class="torrents video-wrapper" style=" margin-top: 10px;  " data="" data-open="" data-very="G3pwcdvhtYK" data-only="zpjg2f76bufh"></div>
</div>
</dd>
<dd class="without_torrents loaded" data-path="/tv/29757-hannibal/season/3">
<div class="episode with_torrents">
<div class="info">
<div class="title" style="    border: 0;border-top: 1px solid #dbdcde;border-bottom: 1px solid #fff; width: 100% ">
Epizoda 2 : Cherry                                                            <span class="air-date"></span>
</div>
</div>
<div class="torrents video-wrapper" style=" margin-top: 10px;  " data="" data-open="" data-very="" data-only="ilg5skdwii1t"></div>
</div>
</dd>
```

At first sight, it seems that there isn't any information about links, but in browser we can see an embedded player that appears after a click on episode's title.

<img width="1313" height="744" alt="Schermata_del_2019-11-14_18-26-56" src="https://github.com/user-attachments/assets/b3606c29-5600-4f59-b4d7-0d6561addcae" />

And where is url? Url is dinamically created with javascript when title is clicked, but no code can do anything without input data... The secret is to find where these data are hidden.

With Dev's Tools in browser, we can read that url for first video is https://onlystream.tv/e/zpjg2f76bufh/
and, coming back to html code, we can see that the id code of first video is stored in value of attribute `data-only` of a `<div>` tag.

It is clear! data-only is for onlystream, data-very for verystream and data-open for openstream. So link for second episode should be https://onlystream.tv/e/ilg5skdwii1t/ (click to see if it is true!)

<img width="1313" height="744" alt="Schermata_del_2019-11-14_18-31-20" src="https://github.com/user-attachments/assets/c007f9e5-4688-48bf-835a-a7d3dbbf283f" />

With previous deductions, we can write our code:

```
            tmp_seasons = tmp_seasons.split('<dt>')
            if len(tmp_seasons)>1:
                del(tmp_seasons[0])
            for s in tmp_seasons:
                s = '<dt>' +s
                seasonName = self.cm.ph.getDataBeetwenMarkers(data, '<dt>' , '</dt>', False)[1]
                printDBG("Season name: %s" % seasonName)
                eps = self.cm.ph.getAllItemsBeetwenMarkers(s,('<dd','>'),'</dd>') 
                for ep in eps:
                    printDBG('----------------------')
                    printDBG(ep)
                    printDBG('----------------------')
                    epName = self.cleanHtmlStr(ep)
                    # data-open="ssksk" data-very="sjsjs" data-only="sssh"
                    linksTab = []
                    video_id_openload = self.cm.ph.getSearchGroups(ep, "data-open=['\"]([^'^\"]+?)['\"]")[0]
                    
                    video_id_verystream = self.cm.ph.getSearchGroups(ep, "data-very=['\"]([^'^\"]+?)['\"]")[0]
                    
                    video_id_onlystream = self.cm.ph.getSearchGroups(ep, "data-only=['\"]([^'^\"]+?)['\"]")[0]
                    if video_id_onlystream:
                        url_onlystream="https://onlystream.tv/e/%s" % video_id_onlystream
                        linksTab.append({'name':'Onlystream', 'url': url_onlystream}) 
                    
                    title = "%s %s %s" % (cItem['title'], seasonName, epName)
                    params = MergeDicts(cItem, {'title': title, 'url' : cItem['url'], 'links_tab': linksTab})
                    printDBG(params)
                    self.addVideo(params)
```




thx for this original Text to [Maxbambi](https://gitlab.com/maxbambi/e2iplayer/-/wikis/A-more-complex-example-of-host-:-building-item-lists-from-HTML)
