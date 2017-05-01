```python
def send_reminder_to_referees():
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
def forgotpassword(request):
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
def _get_user_type(user):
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
def _get_all_user_info(user):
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
def _get_all_admin_info(user, dict):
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
def _get_all_student_info(user, dict):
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
def _get_all_guide_info(user, dict):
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
def view_user_profile(request, username):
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
def send_notification(sender, receiver, message, link):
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
def validate_request(request):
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
def validate_pdf(file_dict):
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
def _add_user_data_to_session(user, request):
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
def login(request):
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
def logout(request):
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
def user_edit_profile(request):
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
def send_text_email(receiver, subject, content):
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
def user_notifications(request):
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
def _verify_user_notification(user, id):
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
def delete_user_notification(request, id):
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
def delete_all_unread_notifications(request):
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
def delete_all_read_notifications(request):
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
def mark_all_notifications_read(request):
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
def mark_notification_read(request, id):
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
def search_user(request):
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
def _clean_user_info_results(data):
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
def search_user_query(request):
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
def get_referee_recommendations(thesis):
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
def get_layout_data(request):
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
def bad_request(request):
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
def not_found(request):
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
def unauthorized_access(request):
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
def forbidden(request):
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
def internal_server_error(request):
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