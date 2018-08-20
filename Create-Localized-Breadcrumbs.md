## Breadcrumbs Theme Object

Configure breadcrumbs render layout from `Breadcrumbs Settings`. 

![temo](https://user-images.githubusercontent.com/3435332/44322991-8a6e7a80-a482-11e8-9683-8aa2e46575e0.gif)

Add breadcrumbs theme object in the Skin Layout Template

```aspx
<%@ Control language="vb" AutoEventWireup="false" Explicit="True" Inherits="DotNetNuke.UI.Skins.Skin" %>
<%@ Register TagPrefix="dnn" TagName="FreeSourceTabLocaleBreadcrumb" Src="~/DesktopModules/FreeSource_TabLocale/Breadcrumb.ascx" %>

<dnn:FreeSourceTabLocaleBreadcrumb runat="server" ID="FreeSourceTabLocaleBreadcrumb" />
<div id="ContentPane" runat="server"></div>
```

## Custom Breadcrumbs

```cs
using DotNetNuke.Entities.Portals;
using DotNetNuke.Entities.Tabs;
using FreeSource.Modules.TabLocale.Components;
using System;

namespace Sample.Controls
{
    public class BreadCrumb : System.Web.UI.UserControl
    {
        protected void Page_Load(object sender, EventArgs e)
        {
            if (!Page.IsPostBack)
            {
                try
                {
                    var localizedBreadCrumbs = new System.Collections.Generic.List<string>();
                    var portalSettings = PortalController.Instance.GetCurrentPortalSettings();                    
                    var breadCrumbs = portalSettings.ActiveTab.BreadCrumbs;
                    
                    // Append root 
                    TabInfo rootTab = TabController.Instance.GetTab(portalSettings.HomeTabId, portalSettings.PortalId);
                    string localizedRootTabName = TabLocaleController.TryGetLocalizedTabName(rootTab.TabID, rootTab.TabName);
                    localizedBreadCrumbs.Add(localizedRootTabName);

                    // Append childs
                    for (int level = 0; level <= breadCrumbs.Count - 1; level++)
                    {
                        var tabInfo = (TabInfo)breadCrumbs[level];
                        string localizedTabName = TabLocaleController.TryGetLocalizedTabName(tabInfo.TabID, tabInfo.TabName);
                        localizedBreadCrumbs.Add(localizedTabName);
                    }

                    Response.Write(string.Join(" > ", localizedBreadCrumbs));
                }
                catch (Exception)
                {
                    //ignore
                }
            }
        }
    }
}
```