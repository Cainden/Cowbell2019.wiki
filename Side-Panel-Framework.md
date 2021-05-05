The side panel framework is driven by two main components, [PanelContainer](https://github.com/Cainden/Cowbell2019/blob/master/Assets/Scripts/ObjectScripts/UIScripts/PanelContainer.cs) and [PanelButton](https://github.com/Cainden/Cowbell2019/blob/master/Assets/Scripts/ObjectScripts/UIScripts/PanelButton.cs). The system is, for the most part, self-contained and constructs itself based on the object hierarchy. It also supports animation.

The two types are derivations of existing Unit UI types. The PanelContainer extends [UnityEngine.UI.Image](https://docs.unity3d.com/2018.3/Documentation/ScriptReference/UI.Image.html) and PanelButton extends [UnityEngine.UI.Button](https://docs.unity3d.com/2018.3/Documentation/ScriptReference/UI.Image.html). As long as the side panel object hierarchy is arranged correctly, the menu will self initialize and navigation will hook itself up. The expected hierarchy is something like ::
* MainPanel (PanelContainer)
  * Shop (PanelButton)
    * Upgrades (PanelContainer)
  * Bell (PanelButton)
    * SomePanel (PanelContainer)
  * Hire (PanelButton)
    * HireScrollView (PanelContainer)

Each PanelContainer has a list of PanelButtons. Each PanelButton can have a child PanelContainer, but it isn't required. At startup, the framework starts at the root PanelContainer object and populates entire hierarchy for the side panel. It works something like ::
* Call Open on root PanelContainer
* That panel container gets references to any buttons it contains
* Foreach button in that container call show to initialize the button
* Each button will then initialize their child containers, and so forth
* Afterwards the sub-panels and buttons will hide themselves.
* Clicking a button will open its child PanelContainer, and show the PanelButtons it contains.

PanelContainer also exposes a few events to other objects, should they need to hook into it. For instance, creating dynamic lists at the time of opening a PanelContainer, look at [WorkerScrollView](https://github.com/Cainden/Cowbell2019/blob/master/Assets/Scripts/ProtoTyping/WorkerScrollList.cs), or adding effects to PanelButtons after the PanelContainer opens. It is also possible to add more events to this type if needed.
* OnPanelPreOpen
* OnPanelPostOpen (Coming Soon)
* OnPanelPreClose
* OnPanelPostClose (Coming Soon)

