```python
def send_notification_to_all_guides(sender, thesis, message):
```

- `user` - `User` model object.
- `message` - `String` object.
- returns
  1. `layout_data` - `list`, data about user
  2. `unread_notifications_count` - `int`, count of unread notifications
- This method sends the notifications to all the guides and co-guides of that particular thesis with a message which will be given as a parameters. 
- Control flow -
  1. Query for all thesis under a guide.
  2. For each thesis retrieve the status.

```python
@login_required
def admin_add_referee(request):
```

- `user` - `User` model object.
- `message` - `String` object.
- returns
  1. `layout_data` - `list`, data about user
  2. `unread_notifications_count` - `int`, count of unread notifications
- This method is used to populate the referees in the database. 
- Control flow -
  1. Query for all thesis under a guide.
  2. For each thesis retrieve the status.

```python
@login_required
def admin_approve_referee(request):
```

- `user` - `User` model object.
- `message` - `String` object.
- returns
  1. `layout_data` - `list`, data about user
  2. `unread_notifications_count` - `int`, count of unread notifications
- This method approves the referees which are suggested by guides and populate them in the referee database.. 
- Control flow -
  1. Query for all thesis under a guide.
  2. For each thesis retrieve the status.

```python
@login_required
def admin_evaluate_reports(request):
```

- `user` - `User` model object.
- `message` - `String` object.
- returns
  1. `layout_data` - `list`, data about user
  2. `unread_notifications_count` - `int`, count of unread notifications
- Write a short sentence about what the method does. 
- Control flow -
  1. Query for all thesis under a guide.
  2. For each thesis retrieve the status.

```python
@login_required
def admin_view_request_for_synopsis(request):
```

- `user` - `User` model object.
- `message` - `String` object.
- returns
  1. `layout_data` - `list`, data about user
  2. `unread_notifications_count` - `int`, count of unread notifications
- Write a short sentence about what the method does. 
- Control flow -
  1. Query for all thesis under a guide.
  2. For each thesis retrieve the status.

```python
@login_required
def admin_evaluate_request_for_synopsis(request):
```

- `user` - `User` model object.
- `message` - `String` object.
- returns
  1. `layout_data` - `list`, data about user
  2. `unread_notifications_count` - `int`, count of unread notifications
- Write a short sentence about what the method does. 
- Control flow -
  1. Query for all thesis under a guide.
  2. For each thesis retrieve the status.

```python
@login_required
def admin_preSubmissionSeminars(request):
```

- `user` - `User` model object.
- `message` - `String` object.
- returns
  1. `layout_data` - `list`, data about user
  2. `unread_notifications_count` - `int`, count of unread notifications
- Write a short sentence about what the method does. 
- Control flow -
  1. Query for all thesis under a guide.
  2. For each thesis retrieve the status.

```python
@login_required
def admin_preSubmissionSeminars_evaluate(request):
```

- `user` - `User` model object.
- `message` - `String` object.
- returns
  1. `layout_data` - `list`, data about user
  2. `unread_notifications_count` - `int`, count of unread notifications
- Write a short sentence about what the method does. 
- Control flow -
  1. Query for all thesis under a guide.
  2. For each thesis retrieve the status.

```python
@login_required
def admin_panel_upload(request, id):
```

- `user` - `User` model object.
- `message` - `String` object.
- returns
  1. `layout_data` - `list`, data about user
  2. `unread_notifications_count` - `int`, count of unread notifications
- Write a short sentence about what the method does. 
- Control flow -
  1. Query for all thesis under a guide.
  2. For each thesis retrieve the status.

```python
@login_required
def admin_panelapproval(request):
```

- `user` - `User` model object.
- `message` - `String` object.
- returns
  1. `layout_data` - `list`, data about user
  2. `unread_notifications_count` - `int`, count of unread notifications
- Write a short sentence about what the method does. 
- Control flow -
  1. Query for all thesis under a guide.
  2. For each thesis retrieve the status.

```python
@login_required
def admin_panelapproval_evaluate(request):
```

- `user` - `User` model object.
- `message` - `String` object.
- returns
  1. `layout_data` - `list`, data about user
  2. `unread_notifications_count` - `int`, count of unread notifications
- Write a short sentence about what the method does. 
- Control flow -
  1. Query for all thesis under a guide.
  2. For each thesis retrieve the status.

```python
@login_required
def admin_panel_print(request,id):
```

- `user` - `User` model object.
- `message` - `String` object.
- returns
  1. `layout_data` - `list`, data about user
  2. `unread_notifications_count` - `int`, count of unread notifications
- Write a short sentence about what the method does. 
- Control flow -
  1. Query for all thesis under a guide.
  2. For each thesis retrieve the status.

```python
@login_required
def admin_conductSeminar(request):
```

- `user` - `User` model object.
- `message` - `String` object.
- returns
  1. `layout_data` - `list`, data about user
  2. `unread_notifications_count` - `int`, count of unread notifications
- Write a short sentence about what the method does. 
- Control flow -
  1. Query for all thesis under a guide.
  2. For each thesis retrieve the status.

``` python
@login_required
def admin_search_student(request):
```

- `user` - `User` model object.
- `message` - `String` object.
- returns
  1. `layout_data` - `list`, data about user
  2. `unread_notifications_count` - `int`, count of unread notifications
- Write a short sentence about what the method does. 
- Control flow -
  1. Query for all thesis under a guide.
  2. For each thesis retrieve the status.

```python
@login_required
def admin_search_student_query(request):
```

- `user` - `User` model object.
- `message` - `String` object.
- returns
  1. `layout_data` - `list`, data about user
  2. `unread_notifications_count` - `int`, count of unread notifications
- Write a short sentence about what the method does. 
- Control flow -
  1. Query for all thesis under a guide.
  2. For each thesis retrieve the status.

```python
@login_required
def admin_student_refresh(request,id):
```

- `user` - `User` model object.
- `message` - `String` object.
- returns
  1. `layout_data` - `list`, data about user
  2. `unread_notifications_count` - `int`, count of unread notifications
- Write a short sentence about what the method does. 
- Control flow -
  1. Query for all thesis under a guide.
  2. For each thesis retrieve the status.