[What goes where?](https://github.com/NottinghamSRN/NottinghamSRN/wiki/What-Goes-Where)

# Creating projects
* Create new `.md` file in the correct directory
* Edit [front matter](https://github.com/NottinghamSRN/NottinghamSRN/wiki/Creating-Editing-Projects#front-matter)
* Add body of content
* Save and commit changes

# Editing projects
* Locate correct `.md` file
* Update [front matter](https://github.com/NottinghamSRN/NottinghamSRN/wiki/Creating-Editing-Projects#front-matter)
* Update body of content
* Save and commit changes

# Front matter
This describes some of the details of the project so it can be easily displayed in a nice fashion. They all follow the same template:

```yml
---
title: Sample Project Title
type: individual
specialism: Sample
supervisor: Dr No
location: City Hospital
years: 3rd and above
timeframe: Before easter
places: 2
---
```

# Editors notes
Unless there is a very good reason file names should not contain spaces, and they should be replaced with a single dash `-`. Using spaces will result in a url similar to `/file%20name/` which is ugly compared to `/file-name/`

In addition strings in the [front matter](#front-matter) must be encased in appropriate quote marks (usually `"`) or escaped if they contain special characters (such as `:`).

Neither of these two issues will be caught be htmltest.