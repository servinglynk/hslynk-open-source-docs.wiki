* New entity called hmis_project_group for maintain project groups.
* New entity called hmis_project_project_group_map for mapping for projects and project group.
* Added new column project_group_id in hmis_user table.
* Created end points for CRUD operations for project group.
  1. Create Project group
  2. Delete Project group
  3. Update a project group
  4. Get a project group
* Created a new endpoint in AccountController for assign a project group to a user.
* Added ProjectGroup model in Account model as a property.
* While creating a user, if user provided project group details same user group will assign to user otherwise session user’s user group will be assigned. 
