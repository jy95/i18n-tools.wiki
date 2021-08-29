# export to_xlsx

### First format of settings.json (Path)
```json
{
   "files":"D:\\TEMP\\TEMP\\tests-for-export\\correct\\files.json",
   "columns":"D:\\TEMP\\TEMP\\tests-for-export\\correct\\columns.json",
   "worksheetName":"Settings 1 - Worksheet",
   "filename":"settings1-output",
   "outputDir":"D:\\TEMP\\TEMP"
}
```

### Second format of settings.json (Object/Array instead of Paths)
```json
{
   "files":{
      "FR":"D:\\TEMP\\TEMP\\tests-for-export\\correct\\fr.json",
      "NL":"D:\\TEMP\\TEMP\\tests-for-export\\correct\\nl.json",
      "DE":"D:\\TEMP\\TEMP\\tests-for-export\\correct\\de.json"
   },
   "columns":[
      {
         "locale":"FR",
         "label":"French translation"
      },
      {
         "locale":"NL",
         "label":"Dutch translation"
      },
      {
         "locale":"DE",
         "label":"German translation"
      }
   ],
   "worksheetName":"Settings 2 - Worksheet",
   "filename":"settings2-output",
   "outputDir":"D:\\TEMP\\TEMP"
}
```

### Third format of settings.json (Include the worksheetCustomizer)
```json
{
   "files":{
      "FR":"D:\\TEMP\\TEMP\\tests-for-export\\correct\\fr.json",
      "NL":"D:\\TEMP\\TEMP\\tests-for-export\\correct\\nl.json",
      "DE":"D:\\TEMP\\TEMP\\tests-for-export\\correct\\de.json"
   },
   "columns":[
      {
         "locale":"FR",
         "label":"French translation"
      },
      {
         "locale":"NL",
         "label":"Dutch translation"
      },
      {
         "locale":"DE",
         "label":"German translation"
      }
   ],
   "worksheetCustomizer":"D:\\workspace\\i18n-tools\\test\\fixtures\\export-xlsx\\worksheetCustomizer-dynamic.js",
   "worksheetName":"Settings 2 - Worksheet",
   "filename":"settings2-output",
   "outputDir":"D:\\TEMP\\TEMP"
}
```

PS: example of worksheetCustomizer file could be found [here](https://github.com/jy95/i18n-tools/blob/master/test/fixtures/export-xlsx/worksheetCustomizer-dynamic.js)

# import from_xlsx

### First format of settings.json (Path)
```json
{
   "input":"D:\\workspace\\i18n-tools\\test\\fixtures\\import-xlsx\\export-xlsx.xlsx",
   "columns":"D:\\TEMP\\TEMP\\tests-for-import\\correct\\columns.json",
   "locales":[
      "FR",
      "NL",
      "DE"
   ],
   "outputDir":"D:\\TEMP\\TEMP\\tests-for-import",
   "suffix":"_settings1"
}
```

### Second format of settings.json (Object/Array instead of Paths)
```json
{
   "input":"D:\\workspace\\i18n-tools\\test\\fixtures\\import-xlsx\\export-xlsx.xlsx",
   "columns":{
      "technical_key":"Technical Key",
      "locales":{
         "FR":"French translation",
         "NL":"Dutch translation",
         "DE":"German translation"
      }
   },
   "locales":[
      "FR",
      "NL",
      "DE"
   ],
   "outputDir":"D:\\TEMP\\TEMP\\tests-for-import",
   "suffix":"_settings2"
}
```

# diff

### With 2 files
```json
{
   "filename":"diff_settings1-JSON",
   "outputDir":"D:\\TEMP\\TEMP",
   "outputFormat":"JSON",
   "files":[
      "D:\\TEMP\\TEMP\\tests-for-diff\\correct\\file1.json",
      "D:\\TEMP\\TEMP\\tests-for-diff\\correct\\file2.json"
   ]
}
```

### With 3 files
```json
{
   "filename":"diff_settings2-JSON",
   "outputDir":"D:\\TEMP\\TEMP",
   "outputFormat":"JSON",
   "files":[
      "D:\\TEMP\\TEMP\\tests-for-diff\\correct\\file1.json",
      "D:\\TEMP\\TEMP\\tests-for-diff\\correct\\file2.json",
      "D:\\TEMP\\TEMP\\tests-for-diff\\correct\\file3.json"
   ]
}
```