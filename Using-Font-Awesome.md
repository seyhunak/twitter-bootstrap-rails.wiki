Setting Font Awesome

-

-**Add the following lines to your "bootstrap_and_overrides.less" file to use FontAwesome instead of the default icons**

-

-> @fontAwesomeEotPath: asset-path('fontawesome-webfont.eot');

-> @fontAwesomeWoffPath: asset-path('fontawesome-webfont.woff');

-> @fontAwesomeTtfPath: asset-path('fontawesome-webfont.ttf');

-> @fontAwesomeSvgzPath: asset-path('fontawesome-webfont.svgz');

-> @fontAwesomeSvgPath: asset-path('fontawesome-webfont.svg');

-> @import "fontawesome";