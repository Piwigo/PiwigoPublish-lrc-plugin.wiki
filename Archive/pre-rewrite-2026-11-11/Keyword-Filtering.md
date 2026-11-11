## Keyword Filtering

Keyword filtering allows fine grained control over which keywords are sent to Piwigo when a photo is published.



- Keyword synonyms will not be checked against the keyword filtering rules regardless of whether the Include Keyword Synonyms option is checked. This option is used only to decide whether keyword synoymns are sent to Piwigo
- If the Include on Export setting in the LrC Keyword Tag editor is not checked then the keyword will not be included regardless of the filter setting - filters only apply to keywords that have this setting checked

- If the Include Full Keyword Hierarchy option is not ticked then only leaf nodes will be considered, otherwise: 
  - Filters will be checked at all levels in a keyword hierarchy, starting at the root node and working down the hierarchy to the leaf node
  - Effect of Inclusion Filter
    - If a node meets the include rule then the whole hierarchy containing that node will be sent to Piwigo
    - A keyword hierarchy with no nodes meeting the inclusion filter will not be sent to Piwigo

  - Effect of Exclusion Filter
    - If a node meets an exclude rule, then that node and all lower nodes in that hierarchy will be excluded, but nodes earlier in that hierarchy will be included