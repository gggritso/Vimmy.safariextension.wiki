## Extra Tab Control

If you’re looking for keyboard shortcuts that I’m not able or willing to implement, I encourage you to look at some other extensions to see if they suit your needs. A good examples of this is the [Tab Options](http://canisbos.com/taboptions) extension.

## Advanced Browser Control

Adding extra shortcuts to the browser is outside the scope of this extension. For example, if you’d like to add shortcuts like `o` or `:` to trigger browser search or the search bar, you’ll need to use a better tool. One example is [Hammerspoon](http://www.hammerspoon.org). [@dbmrq](https://github.com/dbmrq) left [a comment](https://github.com/gggritso/Vimmy.safariextension/issues/4#issuecomment-252381124) with an example Lua script for Hammerspoon that binds `:` to the URL bar, and `/` to the search bar.

```lua
hotkey.bind({"shift"}, ';', function()
    local app = hs.application.frontmostApplication()
    local element = hs.uielement.focusedElement():role()
    if app:name() == "Safari" and not string.find(element, "Text") then
        hs.eventtap.keyStroke({"cmd"}, "l")
    else
        hs.eventtap.keyStrokes(':')
    end
end)

hotkey.bind({}, '/', function()
    local app = hs.application.frontmostApplication()
    local element = hs.uielement.focusedElement():role()
    if app:name() == "Safari" and not string.find(element, "Text") then
        hs.eventtap.keyStroke({"cmd"}, "f")
    else
        hs.eventtap.keyStrokes('/')
    end
end)
```