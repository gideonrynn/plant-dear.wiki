
# Database
This application uses MongoDB Atlas to host it's db.

https://www.mongodb.com/


When using the MongoDB Atlas GUI to sees data, use the insert document option. This inserting as an array of objects, and therefore requires brackets and commas between each object:

```
[
  {"zone":"2b","rangeLow":"-45.0", "rangeHigh":"-40.0","createdAt":"2021-04-04","updatedAt":"2021-04-04"},
  {"zone":"3a","rangeLow":"-40.0", "rangeHigh":"-35.0","createdAt":"2021-04-04","updatedAt":"2021-04-04"},
  {"zone":"3b","rangeLow":"-35.0", "rangeHigh":"-30.0","createdAt":"2021-04-04","updatedAt":"2021-04-04"},
  {"zone":"4a","rangeLow":"-30.0", "rangeHigh":"-25.0","createdAt":"2021-04-04","updatedAt":"2021-04-04"}
]
```

# Dependencies

Use `npm update` to update to the latest safe versions.

Use `npm outdated` to see stable versions and latest versions 

Using `npm i package@latest` to update to the latest version of a package.

Use npm audit to see what dependencies have security vulnerabilities, and npm audit fix to address them. The dependencies that are not identified in the package.json - meaning dependencies of other dependencies - can be updated and tested locally this way.