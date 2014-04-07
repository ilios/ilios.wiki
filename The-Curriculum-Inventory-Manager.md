### Basics

The Curriculum Inventory Manager is a new tool available with Ilios release version 2.3. It is designed to allow Ilios users to craft standards-compliant xml output reports for the AAMC’s new Curriculum Inventory, as well as to provide a platform for modeling new frameworks for the curricula held in Ilios.
Access to the CI Manager is restricted to Course Directors and those users given “developer” role privileges.

In this first iteration, the tools allow for the basic construction of curriculum blocks (“sequence blocks”) and their appropriate population with course and other data. Usage follows the model found in program, course, and group management.
 
It is important to note that all fields in the UI forms are mandatory; there are no fields presented to the user which are not explicitly called for by the specification and standard. For further details on the various attributes available to the CI, please see the detailed information and examples provided by the AAMC at https://www.aamc.org/initiatives/cir/, as well as the Medbquitous standards information at  http://bit.ly/1dPMh8e, or contact the AAMC for additional information.

Reports may be created, edited and/or deleted up until they are “finalized”. Selecting the finalize button saves the report to the database as part of the historical record.
 
Only one report for each year of each program may be in place at any time; this includes finalized reports.

The export created by the report is compliant with the Medbiquitous standards and the AAMC inventory business rules. Once generated it may be delivered directly to the AAMC for input into the CI and MedAPS system. 
 
When building the report, each “block” of the curriculum, regardless of whether it is a track, a set of courses, or a single course, is created as a “sequence block”. Sequence blocks may be nested at any level, so you can put blocks within blocks (within blocks), and so on, as shown below. 

 
Any number of levels may be nested; it is important to note that the highest level block must be created first, as this iteration does not allow for the moving or shifting of blocks from one container to another or one level to another.

It is strongly recommended that the structure of your report is well defined prior to creating it in Ilios; this will facilitate the process of modeling your high level tracks, blocks, and nested sequences.
Note that in the current iteration, it is necessary to create the highest level block in a nested set first, and work down. So in the case of complex parallel and intersecting longitudinal curricular mappings, the topmost container (or curricular title or structure) should be created as your first sequence block. For example, for a block of 1st and 2nd year courses associated together as “Essential Core”, which include 5 major course blocks, as well as a parallel longitudinal program for Foundations of Care, you would first create a block called “Essential Core”, and then within it nest 5 ordered blocks – one for each course --- and then an additional parallel block for Foundations of Care.

Once a report is created in draft form, it becomes available in the “select report” list which appears when clicking the “select report” button at the top left of the screen. Reports may be edited at any time until they are finalized. Once finalized, they may not be modified, and changes to the existing active curriculum or Ilios data will not modify their contents.

### New Configuration Settings

There are two new configuration settings in the /application/config/[default.]ilios.php file that are necessary for the Curriculum Inventory report: `curriculum_inventory_institution_domain` and `curriculum_inventory_supporting_link`. The comments, instructions, details, and config settings themselves are in lines 142 - 176 of the file.

### New Tables

The following tables have been added with version 2.3 to accommodate the CI:

`aamc_method`   
`session_type_x_aamc_method`   
`aamc_pcrs`   
`competency_x_aamc_pcrs`   
`curriculum_inventory_academic_level`  
`curriculum_inventory_export`       
`curriculum_inventory_institution`   
`curriculum_inventory_report`        
`curriculum_inventory_sequence`   
`curriculum_inventory_sequence_block`

The first four tables listed are for the mapping of your local vocabulary and competency data to the standard; default values for all these can be loaded from the script provided with the code, `/database/install/data_population/curriculum_inventory.sql`. We *strongly* recommend running this script on upgrade, and modifying the data to match your local needs once it has run.

For more information on the data tables, please refer to the [data dictionary](https://www.dropbox.com/s/mp2mkhhd927tr4n/2.3.2.DataDictionary.pdf)
