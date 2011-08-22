## URLs

  * GET / => Home page (contains the default story)
  * GET /\<story name\> => Display page containing one story. (Renders JSON on the server.)
  * GET /view/\<story name\> => Displays page containing one story. (Uses client-side viewer/editor)
  * GET /\<story name\>/json => the [[Story JSON]] for the given story.
  * PUT /page/\<story name\>/action => add an action to the Journal for this story.
