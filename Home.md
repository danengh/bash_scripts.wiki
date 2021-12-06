    ![IT@UMN banner with text "University of Minnesota, Driven to Discover"](https://github.umn.edu/CDS/WPS_Documentation/blob/master/Images/ITUMN_Documentation_Banner.jpg)

    <h1 id="overview">Overview</h1>

    Devices in the HST Jamf Server which have not checked in or updated inventory in more than 270 days need to be locked and reported as part of compliance. Automated reports have been set up in the server to check for these devices and then send tickets to TDX and other parties as needed.

    ## Table of Contents
    - [Overview](#overview)
    - [Table of Contents](#table-of-contents)
    - [Computer Reports](#computer-reports)
    - [Stage 1](#comp-stage-1)
    - [Stage 2](#comp-stage-2)
    - [Stage 3](#comp-stage-3)
    - [Stage 4](#comp-stage-4)
    - [Mobile Device Reports](#mobile-device-reports)

    ## Computer Reports {#computer-reports}

    Advanced searches have been created in Jamf that report on devices in four different time frames are collected and the list sent to TDX on the first Tuesday of every month.

    ### [Stage 1] No device check-in 179-210 days {#comp-stage-1}

    * Criteria
    * Last Check-in more than 179 days ago
    * Last Check-in less than 210 days ago

    * Reports
    * Email addresses
        * help@umn.edu
        * amantey@umn.edu
        * rich0220@umn.edu
        * brentchr@umn.edu
    * Schedule
        * 1st Tuesday of every month
    * Body

    ```
    macOS devices that have not checked in between 179 and 210 days

    Service Desk: Assign this ticket to Desktop Support-All

    Desktop Support:
    Reach out the last known user of these devices to determine if they are still in use, have been recycled or are lost or stolen.
    --Devices which are recycled: Determine who/how they were recycled, update asset record and notify T3 Apple Product Support to remove the computer record from Jamf
    --Devices which are still in use: Remediate following the KB article for re-enrolling devices into Jamf
    --Devices which are lost or stolen: Follow the lost and stolen device procedure
    ```
    ### [Stage 2] No device check-in 209-240 days {#comp-stage-2}
    * Criteria
    * Last Check-in more than 209 days ago
    * Last Check-in less than 240 days ago

    * Reports
    * Email addresses
        * help@umn.edu
        * amantey@umn.edu
        * rich0220@umn.edu
        * brentchr@umn.edu
    * Schedule
        * 1st Tuesday of every month
    * Body

    ```
    macOS devices that have not checked in between 209 and 240 days

    Service Desk: Assign this ticket to Desktop Support-All

    Desktop Support:
    Reach out the last known user of these devices to determine if they are still in use, have been recycled or are lost or stolen.
    --Devices which are recycled: Determine who/how they were recycled, update asset record and notify T3 Apple Product Support to remove the computer record from Jamf
    --Devices which are still in use: Remediate following the KB article for re-enrolling devices into Jamf
    --Devices which are lost or stolen: Follow the lost and stolen device procedure
    ```

    ### [Stage 3] No device check-in 239-270 days {#comp-stage-3}
    * Criteria
    * Last Check-in more than 239 days ago
    * Last Check-in less than 270 days ago

    * Reports
    * Email addresses
        * help@umn.edu
        * amantey@umn.edu
        * rich0220@umn.edu
        * brentchr@umn.edu
    * Schedule
        * 1st Tuesday of every month
    * Body

    ```
    macOS devices that have not checked in between 239 and 270 days

    Service Desk: Assign this ticket to Desktop Support-All

    Desktop Support:
    Reach out the last known user of these devices to determine if they are still in use, have been recycled or are lost or stolen.
    --Devices which are recycled: Determine who/how they were recycled, update asset record and notify T3 Apple Product Support to remove the computer record from Jamf
    --Devices which are still in use: Remediate following the KB article for re-enrolling devices into Jamf
    --Devices which are lost or stolen: Follow the lost and stolen device procedure
    ```

    ### [Stage 4] No device check-in 269-300 days {#comp-stage-4}
    * Criteria
    * Last Check-in more than 269 days ago
    * Last Check-in less than 300 days ago

    * Reports
    * Email addresses
        * help@umn.edu
        * amantey@umn.edu
        * rich0220@umn.edu
        * brentchr@umn.edu
        * privacy@umn.edu
        * joh13979@umn.edu
        * rwagner@umn.edu
    * Schedule
        * 1st Tuesday of every month
    * Body

    ```
    macOS devices that have not checked in between 270-300 days. Devices will be locked and have been reported to relevant UMN security groups.

    Service Desk: Assign this ticket to T3 Apple Product Support

    T3 Apple Product Support:
    Follow the lost and stolen device procedure
    ```

    ## Mobile Device Reports {#mobile-device-reports}

    Advanced searches have been created in Jamf that report on devices in four different time frames are collected and the list sent to TDX on the first Tuesday of every month.
