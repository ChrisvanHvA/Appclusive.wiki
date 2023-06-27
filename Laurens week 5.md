> 26-06-2023 - 30-06-2023

This week, we started out as planned the previous Friday. Me and Maijla first started working on functionality to assign users to specific checklists. To achieve this, we needed quite a lot more code than I had imagined beforehand. A large part of this code was making sure that the information from the database was correctly displayed on the client. We ended up using some client side Javascript to make the "assign modal" data dynamic per checklist item. Otherwise we'd need a seperate dialog for each checklist item, which we thought was too much overhead for a non core functionality.

Also, I was bored so I decided to implement an "updated_at" column per project. This way, projects can actually be sorted based on when they were last updated. Luckily this wans't too hard since Supabase allows us to define triggers and functions which can be executed when a row is updated. This way, we can automatically update the "updated_at" column when a project is updated. To achieve this, I set a trigger inside the project_checklists table which triggers the following plpgsql function:

```sql
DECLARE
    BEGIN
        IF TG_OP = 'INSERT' OR TG_OP = 'UPDATE' THEN
            UPDATE projects
            SET updated_at = NOW()
            WHERE projects.project_id = NEW.project_id;
        ELSIF TG_OP = 'DELETE' THEN
            UPDATE projects
            SET updated_at = NOW()
            WHERE projects.project_id = OLD.project_id;
        END IF;
    RETURN NULL;
END;
```