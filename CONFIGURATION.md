LOCATION OF CONFIGURATION SCREEN
 All configuration options are on the vocabulary's edit screen:
  admin/content/taxonomy   (or)
  admin/content/taxonomy/edit/vocabulary/$vid

ADJUSTMENTS AND OPTIONS
 Menu: Select under which menu the vocabulary's terms should appear.
  With the current version users can create one group of menu entries for each vocabulary.

 Menu Path Type: Select how the url for the term path should be created.
  Included are Default, Hierarchy and Custom Path.
  To use Hierarchy and/or Custom Path you need to enable the related modules first.
  Menu Path Type = Default: The path will be taxonomy/term/% while Term ID will be passed as argument.
  (multiple arguments possible). This path type uses standard taxonomy display - views is not needed.

  For other path types and their options see: INTEGRATION WITH VIEWS MODULE
  For developers: This is extendable using hook_taxonomy_menu_path().
  See developers documentation for more information. (http://drupal.org/node/380652)

 Syncronise changes to this vocabulary: If selected, the menu will auto update when you
  change a node or term. Recommened to always have this selected.
  When you change the generated menu with the core menu function, i.e. move it or change the structure,
  these changes most probably get lost when adding a new taxonomy term because Taxonomy Menu rebuilds
  the menu without knowing about the changes made elsewhere.

 Display Number of Nodes: Displays the number of nodes next to the term in the menu.
  If option "Display Descendants" is enabled also descendents will be counted.

 Hide Empty Terms: Does not create menu links for terms with no nodes attached to them.

 Item for Vocabulary: Create a menu link for the vocabulary.
  This will be the parent menu item.

 Auto Expand Menu Item: Enables the 'Expand' option when creating the menu links.
  This is useful if using 'suckerfish' menus (pull down menus) in the primary links.

 Display Descendants:  Alters the URL to display all of child terms.
 <base path>/$tid $tid $tid $tid
  When this is set, the Path Alias (module PATHAUTO) is not applied.

 Select to rebuild the menu on submit: Deletes all of menu items and relationships between
  the menu and terms and recreates them from the vocabulary's terms.
  This will create new mlid's for each item, so be careful if using other modules to extend
  the menu functionality.
