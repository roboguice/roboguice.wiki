Inheriting from the RoboGuice classes
=====================================

Make sure you're using the RoboGuice versions of Android classes. For each of your activities, services, and fragments, make sure they inherit from one of these classes instead of from the normal Android classes:

-   RoboActivity
-   RoboListActivity
-   RoboExpandableListActivity
-   RoboMapActivity
-   RoboPreferenceActivity
-   RoboAccountAuthenticatorActivity
-   RoboActivityGroup
-   RoboTabActivity
-   RoboFragmentActivity
-   RoboLauncherActivity
-   RoboService
-   RoboIntentService
-   RoboFragment
-   RoboListFragment
-   RoboDialogFragment
-   etc.

Once you update your classes to extend from the appropriate Robo-version, you'll be ready to use injection!
