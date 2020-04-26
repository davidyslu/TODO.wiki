* `03 APR 2020` - Develop Beta version (v0.1)
    * Features:
        * User can add, remove, and check each item into the list.
        * Item can be distinguished whether it is completed or not.
        * This version without using Vuex.
    * TODO:
        * Display the completed date on each item
        * Use Veux for managing for all events
* `03 APR 2020` - Develop Beta version (v0.2)
    * Features:
        * Use Veux for managing the state of all events
        * Add token (UUID) for each item
        * Make `TodoItem` as an independent model
    * TODO:
        * Enable to modify the content of the existed item
        * Include Semantic UI to update the interface
        * Display the completed date om each item
        * Display all completed items
        * Display all archives items
        * Display a modal for completing all items
* `04 APR 2020` - Develop Beta version (v0.3)
    * Features:
        * Make state-management more structured (i.e., actions, mutations, getters, types)
        * Use Ant-design as new UI library
        * Enable to modify the content of the existed item
    * TODO:
        * Display the completed date om each item
        * Display all completed items
        * Display all archives items
        * Display the progress of finishing
* `05 APR 2020` - Release Beta version (v1.0)
    * Features:
        * Enable to show the different status of items (i.e., all, active, done)
        * Enable to show the progress of current finishing
        * Enable to show the count of items in each status
        * Update the whole UI for operation
        * Release to online-production
    * TODO:
        * Enable for user-login mechanisms
        * Enable to add a new list for a different purpose
* `26 APR 2020` - Fix [Issue#1](https://github.com/yungshenglu/Vue-TodoList/issues/1) (v1.01)
    * Features:
        * Fix the errors in this issue
        * Fix the mechanism of edit mode to false automatically after toggling the item to be done
    * TODO:
        * Add an error report link for user to report 