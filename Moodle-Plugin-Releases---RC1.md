# Moodle Releases

- Fix the issue in the last 3 dev branches.
	For example: if Moodle 3.6 is the latest version, then the fix should be merged to MOODLE_36_DEV, MOODLE_35_DEV and MOODLE_34_DEV.
- For each of the DEV branches:
	- Take the current version from `version.php` (they should all be synced), both build number and version name.
	- Example:
        ```php
        $plugin->component = 'local_mymedia';
        $plugin->release = 'Kaltura release 4.1.5';
        $plugin->requires = 2018051700;
        $plugin->maturity = MATURITY_STABLE;
        $plugin->dependencies = array(
            'local_kaltura' => 2019011435
        );
        ```
 - Run the following command:
    ```
     ./incrementVersion.sh 2019011435 2019041535 4.1.5 4.2.0
    ```
    _**Where**_:

    1<sup>st</sup> argument - current build version (which corresponds to the `local_kaltura` dependency).

    2<sup>nd</sup> argument - new build version (format: `YYYYMMDDXX`, `XX` = Moodle version without the dot. In this case, Moodle 3.5) 

    3<sup>rd</sup> argument - current version number

    4<sup>th</sup> argument - new version number

- Create release notes for each DEV branch and publish the release (releasing for dev only)
- Run the following command: 
    ```
     ./createPackage.sh MOODLE_36_DEV
    ```
    _**Where**_:

    1<sup>st</sup> argument - branch name.

    And attach the created Kaltura_Video_Package_moodle36_2019041636.zip file to the release notes.

- After QA verification - merge each DEV branch to STABLE.