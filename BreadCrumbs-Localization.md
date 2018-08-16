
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