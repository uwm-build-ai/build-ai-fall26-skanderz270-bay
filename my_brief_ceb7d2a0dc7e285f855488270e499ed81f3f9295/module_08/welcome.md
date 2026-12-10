# 👋 Welcome to my app

```sql
SELECT * FROM projects WHERE id = 'study_buddy'
```
{: .query bind="projects" #my_project }

**{= my_project.first.name }** — {= my_project.first.story }

I chose this project because I've been stuck on homework with nobody to ask.

My aim: Both. Free help for students, and some pay for the students who tutor.

My twist: Milwaukee students are matched by their exact course.
