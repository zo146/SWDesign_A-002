```mermaid
classDiagram
    class User {
        <<Abstract>>
        -id: String
        -password: String
        -name: String
        +login(id: String, password: String) boolean
    }

    class Student {
        -studentId: String
        +registerStudent() void
        +viewStudentInfo() Student
        +applyForCourse(courseId: String) boolean
        +viewGrades() List~Course~
    }

    class Professor {
        -professorId: String
        +registerProfessor() void
        +viewProfessorInfo() Professor
        +registerCourse(courseName: String) void
        +inputScore(courseId: String, studentId: String, score: int) String
    }

    class Course {
        -courseId: String
        -courseName: String
        -score: int
        -grade: String
        -studentId: String
        -professorId: String
        +calculateGrade(score: int) String
        +getCourseInfo() Course
    }

    User <|-- Student
    User <|-- Professor

    %% 관계 및 다중성 설정
    Professor "1" -- "1..3" Course : manages
    Student "3..5" -- "30..35" Course : enrolls

    note for Course "calculateGrade(score: int) String:\n90↑:A, 80↑:B, 70↑:C, 70↓:D"