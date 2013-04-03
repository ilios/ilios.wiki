( _this page will continue to be expanded as we collect common questions and answers, and as new items arise they will be shared via the ilios mailing lists as well_ )

---

**_Q: Does Ilios have a size limit on Learning Materials?_**

**_A: Yes!_**

Ilios enforces a hard file-upload-size-limit for learning materials of 105MB.

For lectures and other similar media, where the likely method of delivery is streaming/viewing from the server, rather than downloading, they should be stored elsewhere, and the link to it should be the resource saved in Ilios.

For a typical user, the download of a 105MB file will take between 3-10 minutes on a fast broadband connection, longer on a slow connection; anything that size or larger is not ideal for a student trying to access info in a timely manner.

Keep in mind though, that the setting in Ilios are only one potential throttle on upload size limits: PHP configuration defaults are much less. You may have to bump the values for the following config options in your php.ini file accordingly:

    post_max_size
    upload_max_filesize

For example, the following will set the upload limit to 105mb.
(Please note that both settings must be adjusted)
   
       post_max_size = 105M
       upload_max_filesize = 105M

After making adjustments to your php.ini file, make sure to restart your web server.

REFERENCES:

[Ilios User Guide](https://www.dropbox.com/sh/bukyhz0ji1o9kmk/qK-Zq3FJ1L), release version 2.2, pp. 27-29.

[http://www.php.net/manual/en/ini.core.php#ini.post-max-size](http://www.php.net/manual/en/ini.core.php#ini.post-max-size)

[http://www.php.net/manual/en/ini.core.php#ini.upload-max-filesize](http://www.php.net/manual/en/ini.core.php#ini.upload-max-filesize)

----

**_Q: When you roll over a course in Ilios from one year to the next, will it keep all its associated data and relationships?_**

**_A: Yes -- Mostly._**

A course will carry along with it all the basic course data: sessions and their objectives and attributes, including links to course objectives, the course definition and its attributes, all learning materials, assigned topics and MeSH terms, etc. A user has the option of replicating all the scheduled offerings from the original course, and placing them on the calendar for the new course. This is the default option; you may also choose to create the new course without scheduled offerings, retaining only the course and session curricular data.

But please note that if a course is rolled over into a new academic year (one other than that of the original course), **_links up to programs, their associated competencies, and program cohort relationships will not be maintained_**. Learner group relationships are _never_ rolled over with course information from one academic year to another. This means that the relationships between course objectives and program objectives are reset on rollover, and the assigned program cohort(s) of the original course will not appear in the new rolled over course.

For courses cloned into the same academic year as the original course, programs, their associated competencies, and cohort relationships _will_ be maintained and presented in the summary for review. 

The reason for this is that programs and their associated objectives cohorts and competencies are associated to a course via the cohort of students traveling through a given program, and attached to the course. These issues fall outside the construct of the course as a stable entity year over year (your students will be different each term, guaranteed), and so a course must be re-hooked up to the programmatic level and its competencies each year.

While we have plans to create a more automated and streamlined workflow and method for capturing, cloning, and re-associating this higher level data, we don't yet have the resources to throw at the development of the feature set. If anyone in the community is wanting to take a stab at it, we'd love to hear from you. Until we can tackle this, rollover only rolls over courses and what they contain, and not their external relationships to groups, cohorts, and programs.

REFERENCES:

[Ilios User Guide](https://www.dropbox.com/sh/bukyhz0ji1o9kmk/qK-Zq3FJ1L), release version 2.2, p. 38.