# Python Regular Expressions
- [Python regular expression documentation](#python-regular-expression-documentation)

## Python regular expression documentation
* https://docs.python.org/2/library/re.html
* https://docs.python.org/3/library/re.html
* https://www.regular-expressions.info/python.html

In the following options, GAM uses Python Regular Expressions to select or match.
When selecting/matching, Gam uses the match function which always looks for a match at the beginning of a string.
```
* `matchfield|skipfield <FieldName> <RegularExpression>`
* `emailmatchpattern <RegularExpression>`
* `namematchpattern <RegularExpression>`
* `descriptionmatchpattern <RegularExpression>`
* `owneremailmatchpattern <RegularExpression>`
* `regex:<RegularExpression>`
* `attachmentnamepattern <RegularExpression>`
```
* `matchfield|skipfield "^Foo Bar$"` - match the entire string "Foo Bar"
* `matchfield|skipfield "Foo Bar"` - match a string that starts with "Foo Bar"
* `matchfield|skipfield ".*Foo Bar"` - match a string that contains "Foo Bar"
* `matchfield|skipfield ".*Foo Bar$"` - match a string that ends with "Foo Bar"


In the following options, GAM uses Python Regular Expressions to select items from a field for replacement.
When replacing, Gam uses the sub function which looks for a matches anywhere in a string.
```
* `keypattern <RegularExpression> keyvalue <String>`
* `updateprimaryemail <RegularExpression> <EmailReplacement>`
* `search <RegularExpression> replace <LabelReplacement>`
```

* `search "^Foo Bar$" replace "Doodle"` - replace the entire string "Foo Bar" with "Doodle"
* `search "^(.+) (.+)$" replace "\2 \1"` - swap the two words separated by space, e.g. "Foo Bar" becomes "Bar Foo"
* `updateprimaryemail "^(.).*_(.+)@(.+)$" <\1\2@\3>` - replace "first_last@domain.com" with "flast@domain.com"
