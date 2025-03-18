# Route /App/Organisation/datacatalogue


### Code Behind 

Loads user details and organisation datasets via passed in locals supabase and locals user id.  
Also loads lookup data for drop downs etc 

### Page

Makes API calls to datacatalogue API

### Notes

Uses export let data, this needs updating for V5 of Svelte to use the correct V5 store and reactivity.

Uses code behind to load data.  WE should change this to an API call(s) to enable the use of skeletioning