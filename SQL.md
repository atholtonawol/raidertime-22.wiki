**Copy a column from one table to another
```
UPDATE studenttest 
    SET teacherInfo = (
        SELECT teacher
        FROM raidertime_schedule
        WHERE CONCAT(studenttest.lastName, ", ", studenttest.firstName, " ", LEFT(studenttest.middleName, 1), ".") = raidertime_schedule.fullName
        	OR CONCAT(studenttest.lastName, ", ", studenttest.firstName) = raidertime_schedule.fullName
    )
```