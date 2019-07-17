# Summary

Examination project on the subject "Application Development Using WPF", performed by me at the computer academy STEP. The project consists of one project, which is a graphical application on WPF. I didn't divide the logical parts of the solution into separate projects, as this would cause a "circular dependence".

Project grade: 12/12. Lecturer: **Vasilenko Igor Grigorevich**

# Architecture

**Patterns: MVVP and Strategy**

MVVM is used as an architectural pattern, since it is a WPF application, and the implementation without this pattern is hello to complex scalability and high complexity of working with the program code to other developers.

Among the design patterns used Strategy. This is necessary to ensure the dynamic localization of the application.

## Data storage

Data storage is performed locally as binary serialization files. This method of data storage is chosen, since JSON loses the bit graph in speed. In turn, XML is very much inferior to JSON, among such aspects: security and speed of work with a large amount of information.

## The expected principle of the program

The expected principle of working with the program involves working with the product catalog. The user can perform CRUD operations with products. Information can be saved to a file and after the next launch - the application will use the data that was saved last time. The product can have a set of photos, your can add / delete photos and scale their size when displayed. When your add a photo, it is stored in the local directory of the program, and as a result, the possibility of obtaining exceptional situations when working with the program is minimized.

## Problems

**During the presentation of the project, no errors were detected.**