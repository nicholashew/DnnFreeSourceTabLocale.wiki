## Build a Localized Menu

Create a `NodeManipulator.cs` in App_Code folder, build your desired localized menu.

See [DDRMenu](http://www.dnnsoftware.com/wiki/ddrmenu-reference-guide) for more reference guide.

```cs
using DotNetNuke.Entities.Portals;
using DotNetNuke.Web.DDRMenu;
using FreeSource.Modules.TabLocale.Components;
using System;
using System.Collections.Generic;

namespace Sample
{
    public class NodeManipulator : INodeManipulator
    {
        private Dictionary<int, LocalizedTabInfo> _localizedTabList;

        public Dictionary<int, LocalizedTabInfo> LocalizedTabList
        {
            get
            {
                if (_localizedTabList == null)
                {
                    var dict = new Dictionary<int, LocalizedTabInfo>();
                    var localizedTabs = TabLocaleController.GetLocalizedTabs(true);

                    foreach (var localizedTab in localizedTabs)
                    {
                        dict.Add(localizedTab.TabID, localizedTab);
                    }

                    _localizedTabList = dict;
                }
                return _localizedTabList;
            }
        }

        List<MenuNode> INodeManipulator.ManipulateNodes(List<MenuNode> nodes, PortalSettings portalSettings)
        {
            LocalizedNodes(ref nodes);
            return nodes;
        }

        void LocalizedNodes(ref List<MenuNode> nodes)
        {
            if (nodes != null)
            {
                foreach (var node in nodes)
                {
                    try
                    {
                        LocalizedTabInfo localizedTabInfo = null;
                        if (LocalizedTabList.TryGetValue(node.TabId, out localizedTabInfo))
                        {
                            string localizedTabName = localizedTabInfo.TabLocalizedTabName;
                            if (!string.IsNullOrEmpty(localizedTabName))
                            {
                                node.Text = localizedTabName;
                            }
                        }
                    }
                    catch (Exception ex)
                    {
                    }

                    // recursive localize nodes
                    if (node.HasChildren())
                    {
                        List<MenuNode> childNodes = node.Children;
                        LocalizedNodes(ref childNodes);
                        node.Children = childNodes;
                    }
                }
            }
        }
    }
}
```

## Skin Layout Template

Register `DDRMenu` in your skin file, and use the `Sample.NodeManipulator`.

```ascx
<%@ Control Language="vb" AutoEventWireup="false" Explicit="True" Inherits="DotNetNuke.UI.Skins.Skin" %>
<%@ Register TagPrefix="dnn" TagName="MENU" Src="~/DesktopModules/DDRMenu/Menu.ascx" %>

<dnn:MENU ID="dnnMenu" MenuStyle="BootStrapNav" runat="server" NodeSelector="*" 
  NodeManipulator="Sample.NodeManipulator"></dnn:MENU>
```