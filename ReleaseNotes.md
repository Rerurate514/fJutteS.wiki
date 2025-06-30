## ver 4.0.0
### core
- added updateStyle method to view class
- changed constructor assemble to asemmble method assemble

### jaterials
- delete props, changed to args

### jiperes
- changed "build" property name to "builder" in LimitedProviderScope component
- changed "watchigProviders" property name to "providers" in LimitedProviderScope component

## ver 3.1.0
### core
- eliminated forced override of createWrapView
### jaterials
- changed padding to child
- changed BaseCSS from BorderCSS in Box component
- fixed padding movement

## ver 3.0.1
### jaterials
- fixed ElevatedButton baseCSS undefined Error

## ver 3.0.0
### jexts
- added AppRouter components

## ver 2.8.1
### others
- fixed 2.8.0 component export

## ver 2.8.0
### components
- added LangSwitcher component
- added RelativePositionAnimateSwitcher component
- added onPostBuildMethod to LimitedProviderScope
- added onPreBuildMethod to LimitedProviderScope

### others
- changed auto to 50% in RelativePositions

## ver 2.7.2
### others
- fixed not update index.mjs

## ver 2.7.1
### components
- added lang className to code tag

## ver 2.7.0
### components
- added PageRouter component
- added Scaffold component
- added Header component
- added CodeBlock component
- fixed hover movement

### jiperes
- fixed deletable dependency
- fixed logging in too large object

## ver 2.6.0
### components
- added Slider component
- added Transform component
- added Accordion component
- added Paginations component

### others
- added components tests
- added onRendered method to View

## ver 2.5.0
### components
- added ClippingText component
- added RelativePosition component
- added property isShownUnderline to Link component
- added property webkitCSS to Box component
- added property webkitCSS to Text component
- added property webkitCSS to Image component
- added property background to Box component
- added property baseCSS to Column component
- added property baseCSS to Row component
- added property baseCSS to Stack component
- deleted property border in Card component
- changed property border to borderCSS in Box, Card and Chip components

### others
- added webkitCSS class
- added property webkitCSS to TextCSS
- changed Border name to BorderCSS
- changed property border to borderCSS in BaseCSS
- deleted getter in BaseCSS, TextCSS and FontCSS

## ver 2.4.0
### components
- added ExpandsPanel component
- added Shrink component
- added property isVerticalCenter  to Row component
- added property isHorizontalCenter to Column component
- changed children property in Row component, must expliciytly declare it
- changed children property in Column component, must expliciytly declare it
- changed children property in Stack component, must expliciytly declare it
- ink effect duration shortened in Hover component

### others
- added onDispose method to View interface

## ver 2.3.0
### components
- added LimitedProviderScope component
- added InkEffect to Hover and ElevatedButton
- fixed don't show dataset view name in Widget extends ProviderScope
- changed SpaceBox property, work it when even not set

### others
- able to specify id in assembleView, default is still "fJutteS-Container"

## ver 2.2.1
### components
- fixed textForm is not able to input text at non-settings, "maxLength" and "minLength"

## ver 2.2.0
### components
- added TextForm component
- added TextArea component
- added SimpleDialog component
- added DropDownMenu and DropDownMenuItem
- added FloatingActionButton component
- added property child to Box
- added property clickEffect to Hover
- removed right/left padding in ElevatedButton component
- fixed Hover not working in Card component

## ver 2.1.0
### not fatal but destroy features
- added property BaseCSS from padding, etc in card  

### components
- added Chips component
- added Hover component
- added Clickable component
- added property isJustifySpaceBetween to Row
- added creating before ele and after ele methods, `createBeforeElement`, `createAfterElement`
- added property radius to elevatedButton
- changed property radius default value to "inherit" from "0px" in Card, Center
- added Hover in ElevatedButton

### jiperes
- changed log from id to provider name

### others
- added all prpperty getter in BaseCSS
- added LVL6 ~ LVL10 in ShadowLevel
- changed shodow rendering in ShadowLevel

## ver 2.0.1
### models
- border class constructor changed default to object
- Fixed problem with class names in index.mjs being converted by terser

## ver 2.0.0
### components
- added Margin Component
- added ElevatedButton Component
- added Link Component
- added RadioButton Component
- changed Text Constructor, add TextCSS, add FontCSS
- changed all components constructor, To Object
- added BaseCSS

### jiperes
- added name property to provider class

### others
- update code example
- use rollup plugin, terser
  - updated dict/index.mjs 
