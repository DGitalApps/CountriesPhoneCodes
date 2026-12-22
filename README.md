## CountriesPhoneCodes [![](https://jitpack.io/v/DGitalApps/CountriesPhoneCodes.svg)](https://jitpack.io/#DGitalApps/CountriesPhoneCodes)
## Introduction
Helper to create own phone number prefix calling phone picker. Created for Android's apps.
## Use Library
Gradle dependency
 ```kts
    maven { url = uri("https://jitpack.io") }
  ```
In app Module: 
  ```kts
     implementation 'com.github.DGitalApps:CountriesPhoneCodes:x.x.x' //where x.x.x is current version
  ```
## Usage
 ```kts
    val countriesData = CountryCallingUtil.getAllPhones() // get all data
    val countriesDataTrasnlated = CountryCallingUtil.getTranslated("pl") //get all data in polish language (country name)

    val poland = CountryCallingUtil.getCountryData("pl") //Retrieves contry data if exist by passed country code in ISO2 format
  ```
## Functionalities
List of countries with:
- Country name
- Calling prefix
- Flag as drawable resource (for Android)
- Flag as String (emoji)
- Minimum phone lenght for country
- Maximum phone lenght for country
- Phone's mask (pattern)
- Country names translation:
  - English,
  - Polsish,
  - Ukrainian,
  - Chinese,
  - German,
  - Spanish,
  - French
  - Japanese
  - Korean
  - Portugal
 
## License
MIT License

Copyright (c) DGital Apps

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
  ```
