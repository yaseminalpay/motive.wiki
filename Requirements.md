### Functional Requirements
1. User Account Operations
   1. User shall be able to provide their username, email and password while creating a new account.
   1. User shall be able to login to their account using username and password.
   1. User shall be able to recover their password.

1. Creating Interests
   1. User shall create interest specific groups (interests) providing the title, description, privacy of the interest (public or private) and members. Titles shall be unique.
   1. User shall be the admin of the interest that they have created.
   1. Admin of the interest shall be able to make other members admin.
   1. Admin of the interest shall be able to add new members to the interest or remove members from the interest.
   1. Admin of the interest shall be able to change the privacy setting of the interest, so they can set the privacy to public or private.
   1. If the admin change the privacy of the interest to private, contents of the interest shall directly become private or vice versa.

1. Searching Interests
   1. User shall search interests by title.
   1. Viewing Interests
   1. User shall be able to view interest details (title, description, privacy and subscription status).

1. Subscribing to Interests
   1. Users shall subscribe to an interest after searching them.
   1. User shall send a notification to the admin of the interest to subscribe, if the interest is private.
   1. User shall be able to subscribe to the interest without permission, if the interest is public.

1. Creating contents in the interests
   1. Users shall create text or image contents in the interests providing their title, description, and tags.



1. Searching content
   1. User shall search content by title or tags.

1. Displaying content
   1. User shall view the details (title, description, tags, creator, and vote count) of the content if the interest of the content is subscribed by the user or the content is public. 

1. Voting content
   1. Users shall upvote or downvote the contents.

1. Commenting the content
   1. Users shall comment the content  if they can see the content.

1. Annotating content
   1. User shall be able to add annotations to the content that they have created or the content created by other users.
   1. Annotations shall be in the format of text or image.

1. Displaying annotations
   1. User shall be able to see the existing annotations of content.


1. User profile
   1. Users shall have profile page.
   1. Profile page shall display the name of the user, interests, contents, annotations, and comments created by user.
   1. User profile shall be private or public.

### Non-functional requirements
1. The system shall expose a Rest API allowing interaction with other systems.
1. System shall be able to provide Android and Web client.
1. The system shall use open source libraries and tools.
1. Contents shall be annotated regarding to W3 Web Annotation Standards through a text or image using JSON-LD.

