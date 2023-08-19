Welcome to RideOn-services Wiki

[](https://app.eraser.io/workspace/Yz95CMdzUBRlzS05Jo8D?elements=t5tt9cVvzIWzDoBnPBXw9Q)

RideOn-services is a backend application written using NestJS and MongoDB. It serves as the backbone for the RideOn Webapp, a user-friendly platform that enables employees to submit cab requests to the admin effortlessly. By providing essential details such as pickup time, pickup location, drop location, and project code, employees can conveniently request transportation services.

Key Features:

* **Cab Request Management:** RideOn WebApp allows employees to submit cab requests, making it seamless to schedule transportation for their needs.

* **Admin Approval System:** All cab requests are forwarded to the company's admin team, where they can efficiently approve the requests by assigning a third-party vendor. In the event of rejection, a valid rejection reason can be provided.

* **MongoDB Database:** RideOn-services employs MongoDB as the primary database, ensuring robust storage of all requests, vendor lists, and user roles.

* **User Authentication:** User login is securely managed through Auth0, offering reliable authentication and enhanced security for users.

How to Get Started:

1. To use RideOn-services and integrate it into your project, follow these steps:

2. Installation: Begin by cloning the RideOn-services repository from GitHub.

3. Environment Setup: Set up your development environment by installing Node.js and MongoDB.

4. Configuration: Configure the necessary environment variables for MongoDB connection and Auth0 credentials, see `.env.sample` file

5. Install Dependencies: Install all required dependencies by running npm install.

6. Start the Server: Launch the backend server by running npm run start.

7. Integrate with RideOn Webapp: Connect your RideOn Webapp frontend with RideOn-services backend by using the API endpoints provided.


Contributing:

We welcome contributions from the community! If you find any bugs, have feature requests, or want to contribute improvements, please submit an issue or pull request on the GitHub repository.

