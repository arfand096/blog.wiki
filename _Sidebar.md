Template parameters

This template prefers inline formatting of parameters.

Parameter	Description	Type	Status
name (param)	1	
parameter name (similarly 2, 3, …). Note that if all of the parameters beginning with a number are removed from the template, the usage notes will state "The template takes no parameters."

String	optional
aliases (param)	1aliases	
List of aliases. An alias is an alternative name for the parameter that may be used instead of (not in addition to) the primary name. Separate them by '''/''' (a slash)

String	optional
description (param)	1d 1d-en 1description 1description-en	
description of the parameter (similarly 2d, 3d, …)

String	optional
TemplateData description (param)	1d-td 1d-td-en 1description-td 1description-td-en	
description of the parameter (similarly 2d-td, 3d-td, …) for the TemplateData extension which does not accept Wiki-markup. If this parameter is omitted, 1d is used. You can always override the defaults specifically for TemplateData by appending "-td" to the parameter-name. You can specify a language by appending your language-code. E.g. "3d-td-en" would be the English translation of the description of parameter 3 which will be used in TemplateData.

String	optional
default (param)	1def 1def-td 1default	
default value for the parameter (similarly 2def, 3def, …)

Unknown	optional
label (param)	1label 1label-en 1label-td 1label-td-en	
A (very) brief name for the parameter. Try to keep under 20-ish characters. '''1label-de''' would be the German translation of this label.

String	optional
set (param)	1set	
Label and ID of a set in one. Multiple parameters can be grouped in a set, if either none or all of them must be supplied. Try to keep under 20-ish characters.

String	optional
status (param)	1stat 1stat-td 1deprecated 1required	
status of the parameter (similarly 2stat, 3stat, …); possible values:

required<sup>[''[[
en:Wikipedia:Please_clarify|clarification needed]]'']</sup> &nbsp;
optional &nbsp;
optional-
optional and not present in the standard form
deprecated &nbsp;
Default
optional
String	optional
type (param)	1type	
The type of the parameter, for (soft) type hinting. Please refer to the [https://github.com/wikimedia/mediawiki-extensions-TemplateData/blob/master/Specification.md#34-type list of possible values].

String	optional
description (template)	desc desc-en description description-en desc-td description-td	
description of what the template does

String	required
example	example	
Example use (works with a single unnamed parameter only). There is also '''example2''' for a second example.

String	optional
example-result	example-value	
If there is more than one parameter you would like to show or if there are named parameters, use:

String	optional
translation info	i18n-desc	
additional info about the localization

String	optional
mediawiki-message	i18n-mediawiki-msg	
When using “mediawiki-msg” as method, optionally put the name of the message here. Falls back to:

String	optional
translation method	i18n-method	
method the localization is achieved by. Known values:

autotranslate
using [[:Template:Autotranslate|<span style="font-family:monospace,monospace;">&#123;&#123;Autotranslate&#125;&#125;</span>]] or applying a similar method
switch
using [[:Template:LangSwitch|<span style="font-family:monospace,monospace;">&#123;&#123;LangSwitch&#125;&#125;</span>]] in the template itself
-
no localization needed
custommediawiki-msg
using MediaWiki namespace messages
mediawiki-msg
using MediaWiki namespace messages, translated on [[translatewiki:|translatewiki.net]]
ext.translate
using [[:Template:Autotranslate|<span style="font-family:monospace,monospace;">&#123;&#123;Autotranslate&#125;&#125;</span>]] or applying a similar method on a subpage that is marked for translation using the translate extension
String	optional
translation-subpage	i18n-subpage	
When using “ext.translate” as method, optionally put the name of the sub-page here. A dot (<code>.</code>) means that the current template hosts the translation on its subpages directly.

Default
i18n
String	optional
lines print	
Use parameter '''print''' instead.

Unknown	optional
must be subst	mustbesubst	
Set to "yes" (or any value) if the template must be substituted. This puts "subst:" into the template example under "usage".

String	optional
title (template)	name	
name of the template <small>''(needed for viewing the documentation on another page than the template page, in particular for viewing the documentation page separately)''</small>

Default
<small>{{'''BASE'''PAGENAME}}</small>
Page name	required
namespace	namespace	
namespaces, the template is intended to be used in; possible values:

all
talks
contents
Main
Talk
User
User talk
Commons
Commons talk
File
File talk
MediaWiki
MediaWiki talk
Template
Template talk
Help
Help talk
Category
Category talk
Creator
Creator talk
Special
Any other values will show as “unknown”.
Default
no namespace specified
String	required
placement	placement	
placement on the page. Possible values:

top &nbsp;
bottom &nbsp;
licence &nbsp;
source &nbsp;
String	optional
print	print	
The way the parameters are typically arranged (horizontally or vertically). Possible values: '''multi''' - parameters arranged in multiple lines; '''one''' - one line; '''infobox''' - multiple lines and space padding in front of the ''=''.

Default
one (if type param ≠ '''infobox''')
String	optional
relies on	relieson	
list of templates on which the template's basic functionality relies

String	optional
see also	seealso	
relevant links (put in a list of them)

String	optional
categorizes into	setscats	
what categories are automatically set by the template (put in a linked list of them)

String	optional
shorthand	shorthand	
shorthand for easy use (redirects to main template). See examples [[Template:CatDiffuse/doc|here]] and [[Template:Cat see also/doc|here]] of lists of redirects, and searches for more.

String	optional
type (template)	type	
what type is the template (infobox, formatting, licence tag, …)

String	optional
usage-notes	usage-notes	
notes about the correct usage of the template

String	optional
expose TemplateData	useTemplateData	
whether to expose TemplateData - Omitting means "false", setting to 1, true or yes, "true". Setting to only will suppress the house-made table. Setting useTemplateData to "export" will turn TemplateBox into a preformatted Copy & Paste template.

String	optional
usergroup	usergroup