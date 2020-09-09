The first operational block in the TOMP API is the Privacy & Registration or deregistration block. This block offers the possibility for users to either delete, sign-up or log-in into their account with the MP. The TOMP API would enable the possibility to use the costumer account with a specific TO to log-in into the MP system.

Planning forms the exploration phase of a trip, where options are explored by the User through the MP. The MP has an archive of (semi-)static general information which is periodically retrieved from the TO. Thus, the MP can check real-time availability of assets to give different travel options to the User. Table 1 presents the functions between the MP and TOs within the planning process, which relate to the user stories presented earlier in §4 and to available API calls from similar API specifications.

Table 1. Functions between the MaaS Provider and Transport Operator within the planning process

|Category|Function|User Story<br>See [Appendix A.4](https://github.com/TOMP-WG/TOMP-API/wiki/A.4-Overview-of-the-User-stories) |Reference|
|---|---|---|---|
|Planning|Update static operator information > provide static operator information|1.2; 1.6; 2.1; 2.2; 2.3; 2.4; 3.4|General Information [from GBFS]|
|Planning|Check availability of trips > Verify availability and temporarily reserve asset|1.1; 1.2; 2.1; 2.2; 2.3; 3.2|Asset availability and competences [from GBFS and amended]|

![Registration and Planning Modules](https://github.com/TOMP-WG/website/blob/master/wiki/images/Wiki_F5_Operational_view_Registration_planning_2.png)<br>
Fig. 5: Operational view of the Registration & Planning modules

<< [[ Operational view of the API ]]