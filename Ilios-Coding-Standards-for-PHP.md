The aim of this page is to provide complete and consistent guidelines for formatting PHP source code and inline documentation for programmers on the Ilios project.

These coding standards are in large parts derived from [Zend Framework Coding Standard for PHP](http://framework.zend.com/manual/en/coding-standard.overview.html) [license](http://framework.zend.com/license).

## File Formatting

### General

Omit closing PHP tags (`?>`).

### Indentation

Fours spaces, no tabs.

### Line Length

Aim for 80 characters. The maximum line length for code is 120 characters.

### Line Endings

Follow Unix text file convention. Use a single linefeed (LF) character.

### Character Encoding

UTF-8, no BOM.

## Naming Conventions

### CodeIgniter vs. Library Components

For code extending CodeIgniter base components, such as controller and model classes, we are in large parts [bound by the conventions of the framework](http://codeigniter.com/user_guide/general/styleguide.html#class_and_method_naming).
However, these restrictions do not apply to Ilios library components.

The following sub-sections will provide naming conventions for these library components.

### Class And File Names

Ilios provides an autoloading mechanism that relies on a naming convention which ensures that classes can be mapped by their name to the files and directories in which they are stored.

The root level directory of Ilios' code library is `Ilios` (located under `web/application/third_party`). 
Therefore, each class in the Ilios code library starts with `Ilios`.
All classes are stored hierarchically under this root directory.

Class names may only contain alphanumeric characters, and underscores in place of path separators.

For example, the class named `Ilios_Ldap_Iterator` is mapped to the file `Ilios/Ldap/Iterator.php`, and vice versa.

It is _recommended_ to capitalize the first character in each word that makes up a class name.

### Abstract Classes

The default class naming conventions apply for abstact classes.

```php
<?php
abstract class Ilios_UserSync_Process
{
    // ...
}
```

### Interfaces

The default class naming conventions apply for interfaces.

```php
<?php
interface Ilios_UserSync_ExternalUser_Factory
{
    public function createUser(array $properties);
}
```

### Functions and Methods

* function/method names must start with a *lowercase character*
* furthermore, *non-public* methods/functions should be be indicated via a *single underscore* (`_`) prefixing the name
* function names consisting of *multiple words* must be *camelCased*
* getter-methods should be prefixed with `get` for non-boolean return values, and `is` or `has` for boolean return values.
* setter-methods should be prefixed with `set`

```php
<?php
// public method
public static function implodeListForMail (array $list, $separator = ', ', 
    $maxLineLength = Ilios_MailUtils::RFC2822_RECOMMENDED_LINE_LENGTH)
{
    // ...
}

// protected method
protected function _run ($processId, Ilios_Logger $logger)
{
    // ...
}

// getter
public function getName ()
{
    return $this->name;
}

// boolean getter
public function isEnabled ()
{
    return $this->enabled;
}

// setter
public function setName ($name)
{
    $this->name = $name;
}
```

### Variables and Class Members

* use access modifiers `public`, `protected` or `private` to indicate visibility of class members
* variable names should consist of alphanumeric characters and should start with a lowercase alphabetic character
* non-public class members should have their variable names prefixed with a single underscore
* multi-word variable names should be camelCased

```php
<?php
abstract class Ilios_UserSync_Process
{
    protected $_syncExceptionDao;

    protected $_processName;

    // ...
}
```

### Constants

* all uppercase
* multiple words must be separated by underscores

```php
<?php
if (! defined('ILIOS_WEB_ROOT')) {
    define('ILIOS_WEB_ROOT',  dirname(ILIOS_TEST_ROOT_DIR));
}

interface Ilios_Config_Defaults
{
    const DEFAULT_VISUAL_ALERT_THRESHOLD_IN_DAYS = 3;
}
```


## Coding Style

### Operators

#### Unary operators

* single space after negation-operator `!`

```php
<?php
if (! false) {
    // ...
}
```

#### Binary operators

* surround operator with single spaces

```php
<?php
$a = 5 + 7;
if (($a || false) && (false == $a)) {
    $a = true;
}
```

#### Ternary operator

* surround each part of the operator with single spaces
* don't stack/nest ternary expressions, use conventional `if/else/elseif` constructs to express more complex comparison operations instead

```php
<?php
$item = $i < ($n - 1) ? $list[$i] . $separator : $list[$i];
```


#### Comparison operators

If applicable, then put the constant value of a comparison operation as the first (left-hand) operand. This should help preventing accidental usage of assignment operators instead of comparison operators.

```php
<?php
if (false === $this->_currentEntry && 0x00 < @ldap_errno($this->_ldap->getResource)) {
    throw new Ilios_Ldap_Exception('Failed to get first entry from LDAP result set.', @ldap_errno($this->_ldap->getResource()));
}
```

### PHP Code Demarcation

Always use the full, standard PHP tags.

```php
<?php 
// ...
```

### Strings

#### String Literals

Use single quote demarcations for string literals.

```php
<?php
$a = 'Die Barberei kommt wieder, trotz Eisenbahnen, elektrischen Drähten und Luftballons.';
```

#### String Literals Containing Apostrophes

If the literal string contains apostrophes then wrap it in double quotes.

```php
<?php
$sql = "SELECT `user_id` FROM `user`";
```

#### Variable Interpolation

Use double-quotes to wrap the string. For consistency reasons, use the complex (curly) syntax for variables everywhere.

```php
<?php
$msg = "Updated user. (Ilios user id: {$enabledUser['user_id']}, UID: {$enabledUser['uc_uid']})"; 
```

#### String Concatenation

* single space before and after concatenation operator `.`
* break lines before into multiples if the character line limit has been reached, with each new line starting with the concat operator
* add padding to have the concatenation operator `.` aligned under the assignment operator `=`

```php
<?php
$message = 'Multiple matches on UID for Ilios user in external user store' 
         . " (Ilios user id: {$nonStudent['user_id']}, UID: {$nonStudent['uc_uid']})";
```

#### Heredoc

* use `EOL` as block delimiter
* no space between `=` and `<<<` in the assigment operator
* single space before delimiter
* do not indent text block

```php
<?php
$query =<<< EOL
SELECT
user_id,
last_name,
first_name,
middle_name,
phone,
email,
added_via_ilios,
enabled,
uc_uid,
other_id,
cohort_id,
primary_school_id,
examined,
user_sync_ignore
FROM `user`
ORDER BY user_id
EOL;
```

### Arrays

#### General

* single space after each comma in list of array elements
* no space between `array` keyword and opening parenthesis

#### Single line arrays

If spaces allows for it then list all elements on one line. 

```php
<?php
$a = array(4, 10, $foo, 'bar' => 'baz');
```

#### Multi-line arrays

* break element list when line character limit has been reached
* start the initial array item on a new line, indented by four characters. the closing parenthesis should be on a new line as well.

```php
<?php
$placeholderTokens = array(
    '%%SCHOOL_NAME%%', '%%SCHOOL_ILIOS_ADMIN_EMAIL%%',
    '%%OFFERING_LOCATION%%', '%%OFFERING_DATE%%',
    '%%OFFERING_START_DATE%%', '%%OFFERING_END_DATE%%',
    '%%OFFERING_START_TIME%%', '%%OFFERING_END_TIME%%',
    '%%CHANGE_TYPE_LIST%%', '%%CHANGE_HISTORY_LIST%%',
    '%%COURSE_TITLE%%', '%%LEARNING_OBJECTIVES_LIST%%',
    '%%SESSION_TITLE%%', '%%SESSION_TYPE%%',
    '%%STUDENT_GROUP_LIST%%', '%%INSTRUCTOR_LIST%%' 
);
```

#### Multi-line, associative arrays

Add padding with white space so that keys and values in all lines are aligned.

```php
<?php
$externalUsers = array(
    array(
        'first_name'      => 'Leah', 
        'last_name'       => 'Learner',
        'middle_name'     => 'New',
        'email'           => 'Leah.Learner@test.com',
        'phone'           => '111-111-1112',
        'is_student'      => true,
        'school_id'       => 3,
        'graduation_year' => 2022,
        'uid'             => 'xxxx111112'
    ),
    // ...
);
```

#### Nested Arrays

Apply padding for each new level of nesting with four spaces.

### Classes

* *opening braces* should be written on a *separate line* underneath the class name

### Functions and Methods

#### General

* for methods, always *declare visibility* via `public`, `protected` or `private` access modifiers
* *opening braces* should be written on a *separate line* underneath the method/function name
* single space before opening parenthesis of the argument list
* commas separating function arguments must be followed by a single space
* _type hinting of function arguments is strongly encouraged_

```php
<?php
public static function implodeListForMail (array $list, $separator = ', ', 
    $maxLineLength = Ilios_MailUtils::RFC2822_RECOMMENDED_LINE_LENGTH)
{
    // ...
}
```

```php
<?php
protected function _run ($processId, Ilios_Logger $logger)
{
    // ...
}
```

#### Constructor

Use the PHP5 constructor syntax.

```php
<?php
public function __construct ($name)
{
    // ...
}
```

### Control Statements

#### If/Else/Elseif

* single space before opening parenthesis of the conditional statement
* single space after closing parenthesis of the conditional statement
* _always_ use braces 
* put opening brace on same line as closing parenthesis
* if conditional statement exceeds maximum line length then break line _prior_ to logic operator

```php
<?php
if (! file_exists($filePath) || ! is_file($filePath)) {
    throw new Ilios_ChangeAlert_Exception("Template file '{$filePath}' not found.",
        Ilios_ChangeAlert_Exception::TEMPLATE_FILE_NOT_FOUND);
} else {
    // ...
}
```

#### Switch

* single space before opening parenthesis of the conditional statement
* single space after closing parenthesis of the conditional statement
* all `case` statements must be indented spaces
* all code within each `case` statement must be indented another four spaces
* single space before colon in `case` statement
* line break after colon in `case` statement

```php
<?php
switch ($extUsersCount) {
    case 0 : 
        // no match, proceed with plan (b)
        // do nothing here
        break;
    case 1 : 
        // exactly one match
        // set $userMatch flag
        $userMatch = true;
        break;
    default : // more than one
        $message = 'Multiple matches on UID for Ilios user in external user store'; 
        $message .= " (Ilios user id: {$nonStudent['user_id']}, UID: {$nonStudent['uc_uid']})";
        throw new Ilios_UserSync_Process_ExternalUserException($message);
}
```

#### For/Foreach/Do/While

* single space before opening parenthesis of the conditional statement, if applicable
* single space after closing parenthesis of the conditional statement, if applicable
* _always_ use braces 
* put opening/closing brace on same line as closing/opening parenthesis
* single space after `do` 
* single space  before `while`
* single space after semicolon in conditional statements

```php
<?php
for ($i = 0, $n = count($list); $i < $n; $i++) {
    $item = $i < ($n - 1) ? $list[$i] . $separator : $list[$i];
    // ..
}
```

```php
<?php
do {
    $this->_userDao->startTransaction();
    $this->_userDao->clearUsersExaminedBit(true);
    if ($this->_userDao->transactionAtomFailed()) {
        $this->failTransaction($transactionRetryCount, $failedTransaction, $this->_userDao);
    } else {
        $failedTransaction = false;
        $this->_userDao->commitTransaction();
    }
} while ($failedTransaction && ($transactionRetryCount > 0));
```

#### Throw/Catch

* _always_ use braces 
* put opening/closing brace on same line as `throw` and `catch` statements
* single space after `throw` 
* single space  before/after `catch`

```php
<?php
try {
    // ...
} catch (Ilios_UserSync_Process_UserException $e) {
    $this->_saveUserSyncException($processId, $nonStudent['user_id'], $e);
    $logger->log($e->getMessage(), $processId, 1, Ilios_Logger::LOG_LEVEL_WARN);
}
```

## Template files

For better legibility, use the [PHP alternative syntax for control structures](http://php.net/manual/en/control-structures.alternative-syntax.php) in template files.

## Inline Documentation

### Documentation format

Must be compatible with the [phpDocumentor](http://phpdoc.org/) format.

### Files

Each file should also include a docblock containing the following info and  phpdoc annotations (underneath the license block)

```php
<?php
/**
  * Short description of the file
  *
  * Long description of the file (optional)
  * 
  * @category Ilios
  * @package Ilios_Package
  * @subpackage Subpackage
  * @copyright Copyright (c) 2010-2013 The Regents of the University of California.
  * @license http://www.iliosproject.org/license GNU GPL v3
  */
```

* the `@category` annotation must always have the value "Ilios"
* the `@package` annotation should correspond to the component name of the class contained within the file, typically consisting of two segments - the "Ilios" prefix followed by component name (separated by a single underscore)
* the `@subpackage` annotation is optional, it should correspond to  the sub-component name of the class contained within the file. Typically, this is the name of the class itself, minus the leading package name.
* the `@copyright` annotation should always list the UC regents as copyright holders.
* the `@license` annotation should provide a link to the license page on the project's website

### Class

Each class should have a docblock containing the following info and annotations

```php
<?php
/**
  * Short description of the class
  *
  * Long description of the class (optional)
  * 
  * @category Ilios
  * @package Ilios_Package
  * @subpackage Subpackage
  * @copyright Copyright (c) 2010-2013 The Regents of the University of California.
  * @license http://www.iliosproject.org/license GNU GPL v3
  */
```

* the `@category` annotation must always have the value "Ilios"
* the `@package` annotation should correspond to the component name of the class contained within the file, typically consisting of two segments - the "Ilios" prefix followed by component name (separated by a single underscore)
* the `@subpackage` annotation is optional, it should correspond to  the sub-component name of the class contained within the file. Typically, this is the name of the class itself, minus the leading package name.
* the `@copyright` annotation should always list the UC regents as copyright holders.
* the `@license` annotation should provide a link to the license page on the project's website

_Yes, this is identical to the the file's docblock, but that's how phpDocumentor likes it._

### Functions and methods

Docblock must include 

* a description of the function
* all arguments, including argument types
* all possible return values
* all possibly thrown exceptions

Example:

```php
<?php
/**
 * Validates an incoming student record from an external user source.
 * 1. Check if the user has a valid ID
 * 2. Check if the user has a valid email address
 * 3. Check if the user can be associated to one of the schools in the system
 * If at least one of the criteria above is not met then an exception is thrown.
 * @param Ilios_UserSync_ExternalUser $student
 * @param array $schoolIds the ids of all school records in the system
 * @throws Ilios_UserSync_Process_ExternalUserException
 */
protected function _validateIncomingStudentRecord (Ilios_UserSync_ExternalUser $student, array $schoolIds)
{
    // ...
}
```

Deprecated functions should be labeled as such via the `@deprecated` annotation.


### Class members and constants

The docblock for class members must include a description and data type of the variable.

```php
<?php
class Ilios_UserSync_Process_StudentProcess extends Ilios_UserSync_Process
{
    /**
     * The user DAO.
     * @var User
     */
    protected $_userDao;
   
    /**
     * The name of this process, should be unique within the system. 
     * @var string
     */
    const SIGNATURE = 'Ilios_UserSync_Process_StudentProcess';
}
```