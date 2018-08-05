WIP

Create a basic illustration of your state shape. Think about what information you need to store for your app to work, and how best to organize it to minimize duplication and maximize ease of access.

Keep these things in mind:

What resources will I be fetching from the database?
What else do I need to keep track of in my app? (current user info, form errors, loading spinners, sorting strategies for lists, etc.)
Create an outline of what your app's store will look like. This should be like a store snapshot, with each slice populated with some dummy data. Remember, we want to separate our concerns to keep it simple, so try to avoid putting every slice at the top-level. It is fairly common to create specific top-level reducers to delegate work to nested reducers. Some examples:

`entities` - contains all resources fetched from database
`ui` - contains view configuration data, such as: sorting, pagination, loading screens, et.
`errors` - contains error information for different forms
