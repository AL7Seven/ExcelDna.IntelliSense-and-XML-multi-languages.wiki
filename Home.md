
# How it works:

After you did create your XML files per country ...

1. Load the module _**SetCountry.bas**_ into your programme. 
2. You may call the `Sub SetLang(ForceLang:="1033")` (_from Sub Workbook_Open of XLAM file -or from somewhere else-_)
	* By default Excel language is the language but you may force which one you want using the country code you want:  `Call SetLang("1033")`
 	* The `Call SetLang("1033")` can be, for example, from the `Sub Workbook_Open` of your MS Office (Excel XLAM file or else)
3. That's it. Check!

_Remember: If you don't force the language, by default it will be the language used by MS Office._

***

# FILE NAMING:

All is based on XML files.

The default naming defined and used by ExcelDNA is: <_XLAM Function FILE Name_> + ".IntelliSense.xml"

**Example**: 
1. If my XLAM is "**AddTwo**.xlam" => <_XLAM Function FILE Name_> = **"AddTwo"**
2. The used ExcelDNA XML file name will be named as: _**AddTwo.IntelliSense.xml**_

For each language **you must** create an XML with the structure as defined by ExcelDNA.
The naming of each will be like that:

<_XLAM Function FILE Name_> + **_** + <_Country short name_> + ".IntelliSense.xml"

**Example**: 
If my XLAM is AddTwo.xlam and the language is English (USA) it short name is **en-US**:

 => <_XLAM Function FILE Name_> + _ + <_Country short name_> + ".IntelliSense.xml" 

The XML file name will be named as: **AddTwo_en-US**.IntelliSense.xml

***
# XML file Structure:
In respect of defined XML file structure defined by ExcelDNA I have added a country definition structure:

		</Function></FunctionInfo>
		<CountryInfo>
			<Country Code="1033" Name="en-US"/>
		</CountryInfo>
	</IntelliSense>

Write it between the closing function information `\</Function></FunctionInfo\>` and `</IntelliSense>`

So, when you create your XML file do not forget to add this.

***

# The general concept schema is:

![Mecanism Schema](https://github.com/user-attachments/assets/21ab69be-3b59-49c0-a22f-52f3165e22df)
