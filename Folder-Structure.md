`grader` will need to store assignments and configuration in a sane way. This will allow `grader` and humans to skim through contents of submissions and results.

Each course (or section of a course) will have its own complete `grader` repository. That's right. For each course, you will need to clone down `grader`. This way, one can modify `grader`'s source code (if it isn't general enough) without impacting any other sections (in this imaginary setup where everyone's using the same box for grading). 

## An Example Setup

Let's consider what the folder hierarchy might look like for CS 1570. Let's assume we cloned down `grader` some time ago, and named our root folder `cs-1570-a` for section a.

```
cs-1570-a/
    assignments/
        assignment1/
            config/
                grader.cfg
                Dockerfile
                grade-script/
                    grade.py
            results/
                student1/
                    student1.json
                    student1.md
                    student1.pdf
                student2/
                    student1.json
                    student1.md
                    student1.pdf
                ...                    
            submissions/
                student1/
                    main.cpp
                student2/
                    main.cpp
                ...
    bin/
        grader.py
    buildout.cfg
    grader.cfg
    var/
        here-be-dragons.txt
```