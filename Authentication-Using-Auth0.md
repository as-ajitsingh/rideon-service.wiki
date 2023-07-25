RideOn-services leverages Auth0, a robust authentication platform, to ensure secure and seamless user login. With the option to authenticate via their Google accounts, users can effortlessly access the platform while maintaining their data's integrity and privacy.

Upon successful authentication, users are automatically assigned the default "employee" role, granting them the necessary permissions to interact with the application's features and functionalities. This ensures a smooth onboarding experience for new users without the need for additional setup steps.

When users interact with the backend API for the first time, RideOn-services creates their records in the backend database, employing the pre-defined "employee" role. This automatic record creation streamlines the registration process, eliminating any manual data entry and reducing administrative overhead.

By integrating Auth0 for authentication purposes and providing a seamless login experience through Google accounts, RideOn-services simplifies user access and enhances the overall user experience. Its ability to dynamically create user records using the "employee" role ensures a smooth and efficient onboarding process, making it an ideal choice for managing user authentication in your application.


Here are the steps to use the APIs, which are all protected by an authentication wall, requiring a valid auth token for access.

Steps to get valid access token -
1. Begin by creating an application specifically for RideOn WebApp on Auth0. (For further information, refer to RideOn WebApp documentation.)
2. Proceed to create an API on the Auth0 portal, which will serve as the backend for your application.
3. Utilize the `audience` value provided by Auth0 and integrate it into your React application.
4. Once a successful login is achieved in the React App, it will receive a valid access token. Utilize this token to interact with the protected APIs and access the desired functionalities securely.

The API access is divided into two categories: Admin APIs and Employee APIs. For employee APIs, no special steps are required as they will work out of the box using the token generated on the frontend. However, to utilize any admin API, it is necessary to promote the user to the admin role.

To achieve this, you can perform the following steps -

1. Initially, make a request to any API with the access token. This action will create a record in the database containing user information such as username, email, authentication ID, etc.
2. Once the user record is created, locate the corresponding user entry in the _users_ collection of the database.
3. To upgrade the user to the admin role, update the _roles_ field in the user's record to include the `admin` role.

Subsequently, the user will be considered an admin and gain access to the admin APIs.
