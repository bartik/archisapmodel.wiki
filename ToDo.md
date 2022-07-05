Since I do not have the privilege to be using exclusively gawk I can not use a multicharacter separator. Otherwise the option to use `<BLANK>`,`<BLANK>` as separator would be possible.

1. "`<BLANK>`Features`<BLANK>`,`<BLANK>`String[]`<BLANK>`sep=,`<BLANK>`,`<BLANK>`MESSAGESERVER`<BLANK>`,`<BLANK>`ENQUE`<BLANK>`"

`    " Fatures "`  
`    "  String[] sep="`  
`    " "`  
`    " MESSAGESERVER "`  
`    " ENQUE "`  

2. "`<BLANK>`Features`<BLANK>`,`<BLANK>`String[]`<BLANK>`sep=`<BLANK><BLANK>`,`<BLANK>`MESSAGESERVER`<BLANK>`ENQUE`<BLANK>`"

`    " Fatures "`  
`    "  String[] sep=<BLANK> "`  
`    " MESSAGESERVER ENQUE "`  

3) "`<BLANK>`SapVersionInfo`<BLANK>`,`<BLANK>`String`<BLANK>`,`<BLANK>`123,`<BLANK>`patch`<BLANK>`456,`<BLANK>`changelist`<BLANK>`7890123`<BLANK>`"

`    " SapVersionInfo "`  
`    " String "`  
`    " 123"`  
`    " patch 453"`  
`    " changelist 7890123 "`  

**CORRECTED**: You can choose any two separataros I have opted for ; as a tuple separator and = as a name/value separator

"`<BLANK>`SapVersionInfo`<BLANK>`,`<BLANK>`String[] sep=;`<BLANK>`,`<BLANK>`version=123;patch=456;changelist=7890123`<BLANK>`"

or

"`<BLANK>`SapVersionInfo`<BLANK>`,`<BLANK>`String[] sep=|`<BLANK>`,`<BLANK>`version=123|patch=456|changelist=7890123`<BLANK>`"

4) " Features , String[] sep=| , MESSAGESERVER|ENQUE "

`  " Fatures "`  
`  "  String[] sep=| "`  
`  "  MESSAGESERVER|ENQUE "`  
