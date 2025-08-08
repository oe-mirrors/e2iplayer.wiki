1. **Adding another new server in urlparser**

Now I want to add in urlparser.py the possibility to find urls in pages from https://mixdrop.co/

There are the types of urls starting with this domain, like these two models: `https://mixdrop.co/f/1f13jq` and `https://mixdrop.co/e/1f13jq`. The first one shows a real page with an embedded player between tags `<iframe>` `</iframe>`, the second one only player.

It is easy to understand that we are interested only in second model of url. So we start to code of function, redirecting first model of url to second one.

```
    def parserMIXDROP(self, baseUrl):
        printDBG("parserMIXDROP baseUrl[%s]" % baseUrl)

        if '/f/' in baseUrl:
            url = baseUrl.replace('/f/','/e/')
        else:
            url = baseUrl
        sts, data = self.cm.getPage(url)
        if not sts:
            return []
```

Viewing source of page, we can see two typical strategies to hide javascript code: using unicode escapes and using packed functions.

* **Unicode escapes**

See this part of javascript code: it is really difficult to read by a human

```
<script type="text/javascript" data-cfasync="false">
/*<![CDATA[/* */
/* Generated 2019-11-16 12:30:57 for "PopAds%20CGAPIL%20A", len 1854 */
 (function(){ var y=window;y["_\x70op"]=[["s\x69\x74\u0065Id",3365713],["\x6d\u0069\u006eB\u0069\x64",0],["p\u006f\x70\u0075\u006e\x64\x65r\x73\x50\u0065r\u0049\u0050",0],["\x64\x65\u006c\u0061\u0079Be\x74\x77\x65e\x6e",0],["de\u0066\x61\u0075\x6c\x74","h\u0074\u0074ps:\u002f/u\x74\x68\x6f\x72\x6e\x65r\x2ei\u006ef\x6f/\x72\u0065\x64\x69r\x65\x63t\u003f\x74\u0069\u0064\u003d\x38\u0031\x34\u00300\u0035&\u0072e\x66=\u006di\u0078\u0064\u0072o\u0070\u002ec\x6f"],["\u0064e\u0066a\u0075\u006ct\u0050er\x44\x61\x79",0],["t\u006fpmo\u0073\u0074L\x61\x79e\u0072",!1]];var c=["\u002f\x2fc\u0031\u002e\x70\u006f\x70\x61ds.\x6e\u0065\u0074\x2f\u0070\u006f\u0070\x2ej\u0073","//\u0063\x32\x2e\x70\x6f\x70a\u0064\x73.\u006e\u0065\x74\x2fp\x6fp.\u006as","/\x2f\x77\u0077\x77.gz\u0061b\u0073\x62\u0064\x64o\u0063wn\u002e\x63\x6fm/\u006d\x68z\x75\u002e\x6a\x73","/\x2fww\x77\x2e\x6bf\u006fzo\u006e\x67\x63v\u006e\u002e\u0063o\x6d\x2f\u0079e\x2e\u006a\u0073",""],g=0,o,l=function(){if(""==c[g])return;o=y["\u0064oc\x75men\u0074"]["c\u0072\x65\u0061t\x65E\x6c\x65\x6d\u0065\x6e\x74"]("\u0073\u0063ri\x70\u0074");o["\u0074\u0079pe"]="\x74\x65\u0078t\x2f\x6a\x61v\x61sc\u0072ip\x74";o["\u0061s\x79n\u0063"]=!0;var z=y["\x64\x6f\u0063\u0075m\u0065\u006e\u0074"]["\x67\x65\x74\u0045\x6cem\u0065\x6etsB\x79\u0054\u0061\x67Na\x6d\u0065"]("\x73c\x72\x69\u0070\u0074")[0];o["src"]=c[g];if(g<2){o["\x63\u0072\u006f\x73\x73Or\x69\u0067\u0069\x6e"]="a\u006e\x6f\x6e\u0079m\x6f\x75\u0073";o["\u0069\x6e\x74\u0065\x67r\x69\x74\u0079"]="\u0073h\u0061\x325\x36-\x38w\x56F\x4c\u0074\u0045\x35\x45\u0075\x30\u0032\x32\x61Gg\u0056\x33\u0074\x43\x45f\u0031\u004fT\x4da\u0075\x6f\x71\x66\u0058\x7046h\x70g\u0045g\x69i\u0041\x3d"};o["\u006fner\u0072o\u0072"]=function(){g++;l()};z["\x70\u0061r\x65\u006e\x74\x4eod\u0065"]["\x69\u006e\u0073e\x72\u0074\x42\u0065\x66\x6fr\x65"](o,z)};l()})();
/*]]>/* */
</script>
```

Some characters of code have been replaced by own unicode code. We can decode all text by this python function

```
     code = self.cm.ph.getDataBeetwenMarkers(data, ('<script' ,'>'), '<script>, False)[1] 
     code = code.decode('unicode-escape').encode('utf-8')
```

By the execution of these lines, previous code becomes:

```
(function(){ var y=window;y["_pop"]=[["siteId",3365713],["minBid",0],["popundersPerIP",0],["delayBetween",0],["default","https://uthorner.info/redirect?tid=814005&ref=mixdrop.co"],["defaultPerDay",0],["topmostLayer",!1]];var c=["//c1.popads.net/pop.js","//c2.popads.net/pop.js","//www.gzabsbddocwn.com/mhzu.js","//www.kfozongcvn.com/ye.js",""],g=0,o,l=function(){if(""==c[g])return;o=y["document"]["createElement"]("script");o["type"]="text/javascript";o["async"]=!0;var z=y["document"]["getElementsByTagName"]("script")[0];o["src"]=c[g];if(g<2){o["crossOrigin"]="anonymous";o["integrity"]="sha256-8wVFLtE5Eu022aGgV3tCEf1OTMauoqfXp46hpgEgiiA="};o["onerror"]=function(){g++;l()};z["parentNode"]["insertBefore"](o,z)};l()})();
```

* **Packed functions**

Some javascript code is hidden (or simply compressed) in particular functions that we need to execute to get source code. It is possible to find these functions, looking for their typical structure: only one `eval` function, which argument is an implicit function with 6 input variables called `p`,`a`,`c`,`k`,`e` and `d`, that take theirs value from a list at the end of function. Some of this variables are arrays (typical `k` and `d`) and the value returned after execution is the hidden code stored in `d` variable.

Example:

```
eval(function(p,a,c,k,e,d){e=function(c){return c.toString(36)};if(!''.replace(/^/,String)){while(c--){d[c.toString(a)]=k[c]||c.toString(a)}k=[function(e){return d[e]}];e=function(){return'\\w+'};c=1};while(c--){if(k[c]){p=p.replace(new RegExp('\\b'+e(c)+'\\b','g'),k[c])}}return p}('2.8="//3-4.5.6/i/7.f";2.o="//3-4.5.6/a/7.b?3=c&e=d";2.g="";2.h="1";2.j="";2.k="/l/m.n";2.9="0";',25,25,'||MDCore|s|delivery4|mixdrop|co|cd5b9db3d4d79b8e27f4b8e9e01b0f89|poster|logopos|v|mp4|ezmV2ukDgIVN1G0pbkCvvw|1573931874||jpg|remotesub|chromeInject|thumbs|referrer|logo|logos|100737ybh1f3|png|vsrc'.split('|'),0,{}))
```

A possible strategy to get the hidden code, often used in e2iplayer, is to execute some javascript code with an external binary called duk (the full name of engine is duktape).
The binary provided with e2iplayer is a little different from one that everyone could download from duktape project's site. It has been modified to prompt a different string at execution and to close itself after few seconds. To call this execution we can use this code:

```
    ret = js_execute( script_to_execute )
    output = ret['data']
```


thx for this original Text to [Maxbambi](https://gitlab.com/maxbambi/e2iplayer/-/wikis/Another-new-server-in-urlparser:-typical-strategies)