    CREATE OR REPLACE FUNCTION update_to_gantt_task()
    RETURNS trigger 
     LANGUAGE 'plpgsql'
     AS
     $BODY$
     DECLARE
        	dura integer = 1;
        	parent_id integer = 0;
     BEGIN
    	if new.date_deadline is not NULL then
      	  dura = DATE_PART('day', new.date_deadline - new.date_start);
        end if;
        if new.parent_id is not NULL then
          parent_id=new.parent_id;
        end if;
  
     update gantt_tasks set start_DATE=new.date_start, text=new.name, duration=dura, parent=parent_id
     where id=new.id;
     RETURN NEW;
    END;
    $BODY$

---

    CREATE TRIGGER trigger_update_to_gantt_task
      AFTER UPDATE
      ON project_task
      FOR EACH ROW
      EXECUTE PROCEDURE update_to_gantt_task();

---


    CREATE OR REPLACE FUNCTION insert_to_gantt_task()
      RETURNS trigger 
        LANGUAGE 'plpgsql'
    AS
    $BODY$
    DECLARE
        	dura integer = 1;
        	parent_id integer = 0;    	
    BEGIN
      if new.date_deadline is not NULL then
      	dura = DATE_PART('day', new.date_deadline - new.date_start);
      end if;
      if new.parent_id is not NULL then
          parent_id=new.parent_id;
        end if;
    
     INSERT INTO gantt_tasks(id, start_date,duration,text,progress,sortorder,parent) VALUES (new.id, 
    new.date_start,dura,new.name,'','',parent_id);
     RETURN NEW;
    END;
    $BODY$

---

    CREATE TRIGGER trigger_insert_to_gantt_task
      AFTER insert
      ON project_task
      FOR EACH ROW
      EXECUTE PROCEDURE insert_to_gantt_task();
