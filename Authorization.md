# Authorization

## Modus operandi

Ilios grants or denies access to its server-side API by checking the given _access levels_ of the user requesting/interacting with a resource.
This implies that authentication-checks ("is the user logged in? what is the user's identity?" ) must _always_ precede authorization checks, since the authorization relies an established user identity to be present at execution-time.

## Access Levels

Ilios defines three access levels, listed in the first column of the matrix below.
Access levels correlate directly to user roles, listed in the second column.
In order to obtain a given access level,  the user must be associated with at least one of the related user roles.

<table border="1" cellspacing="2">
<tr>
<th><em>access level</em></th>
<th><em>requires user-role assignment</em></th>
<th><em>grants access to functionality</em></th>
<th><em>session attribute to check</th> 
</tr><tr>
<td><em>Learner</em></td><td><em>"student"</em></td><td><em>student calendar/dashboard</em></td><td><em><code>is_learner</code></em></td>
</tr><tr>
<td rowspan=6>Instructor</td><td rowspan=6>"faculty", "developer" and/or "course director"</td><td>instructor calendar/dashboard</td><td rowspan=6><code>has_instructor_access</code></td>
</tr><tr>
<td>instructor-group management</td>
</tr><tr>
<td>learner-group management</td>
</tr><tr>
<td>program management</td>
</tr><tr>
<td>course/session management</td>
</tr><tr>
<td>offering management</td>
</tr><tr>
<td>Administrator</td><td>"developer" and/or "course director"</td><td>same as <code>Instructor</code> access-level, plus user-management</td><td><code>has_admin_access</code></td></tr>
</table>

## Implementation details

Access levels are set only once for a given user - during the user-login process.

Ilios will load the current user's user-role associations from the `user_x_user_role` table, and then give the appropriate access levels based on the rules outlined above.

The identified access levels are then cached as flags `is_student`, `has_instructor_access` and `has_admin_access` in the user-session.

<pre><code class="php">
$sessionData = array(
    'is_learner' => $this->user->userIsLearner($user->user_id),
    'has_instructor_access' => $this->user->userHasInstructorAccess($user->user_id),
    'has_admin_access' => $this->user->userHasAdminAccess($user->user_id),
    ...
);

$this->session->set_userdata($sessionData);
</code></pre>

Consecutive access checks are build exclusively around checking these session attributes - there are no further trips to the database to retrieve this info again.

<pre><code class="php">
public function saveCourse ()
{
        $rhett = array();
        $lang =  $this->getLangToUse();

        // authentication check
        if ($this->divertedForAuthentication) {
            $this->_printAuthenticationFailedXhrResponse($lang);
            return;
        }

        // authorization check
        if (! $this->session->userdata('has_instructor_access')) {
            $this->_printAuthorizationFailedXhrResponse($lang);
            return;
        }
...
}
</code></pre>

All access level checks are explicitly wired into each API endpoint ("Controller Action"). 

If the user authorization fails, the response from the server will indicate that access was denied.

* XHR handlers will respond with a JSON formatted array containing an error message (keyed off by `error`) as its sole item
* Full-page requests will be answered by returning the "Access denied" page.

## Current Limitations

Access levels are granted application-wide. There are no checks/boundaries in place that pertain to a user's school affiliations. As a consequence, it is currently possible for users with elevated privileges, such as faculty, to access and modify courses, programs etc. that belong to schools that they are themselves not affiliated with.

A more fine-grained access control mechanism must be implemented to enforce a more restrictive permissions model.