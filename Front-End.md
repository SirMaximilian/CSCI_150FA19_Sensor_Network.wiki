# Front End
## React
React is a javascript library that runs on the browser instead of the server. It has two advantages, one of which is its ability to keep track of states for each component; states allow an element to change based on how its value has been changed. For example, when the node records and sends a new temperature average. The other advantage is its simplified user interface creation through the use of components. React splits the web page into multiple different components, independent of each other, which then can be put together instead of building the web page as a whole. Since each element is independent of one another and can either have a state or be stateless, React allows for the creation of a single page application where elements are updated without the need to refresh the entire web page.


## Purpose of React 
The purpose of React for this project is to help build the user interface for the web app portion of the sensor node network. React.js will help with the visualization aspect of the sensor readings with the use of visual diagrams such as bar charts, pie charts, or graphs. This also makes the process much easier because React already has existing libraries to easily create any and aloo of these visuals. Furthermore, the web app will be displaying multiple different sensor values, such as temperature, humidity, and possibly ground moisture. These readings will have to be constantly updated in order to keep the user up to date on the condition of the environment so the web page will constantly be updated with information from the database and the sensor nodes. This is where its single page application feature, which allows components to update without requiring a refresh of the web page, will be beneficial to the web app allowing users to immediately see any changes to the readings without any input from their end.

## Wireframe
[Website Wireframe](https://www.lucidchart.com/documents/edit/64801bfb-ef49-409e-8452-1d43862b8a95/1pWUSFQkPzdK)

## To Do
Create multiple components for various visualizations of the sensor devices database

Create user login/authentication components to allow specific users to upload data

Create an elegant user interface allowing users to pick which sensor device data they wish to visualize

## Functional Requirements
ID: FR1

TITLE: Navigation Bar

DESC: A Navigation Bar to display the title of the project and a link to the home page.

ID: FR2

TITLE: Configuration Sidebar

DESC: A sidebar that pops out to allow the user to change the data that is being displayed.

ID: FR3

TITLE: Vertical Menu

DESC: A vertical menu on the right side of the graph to allow the user to select which node is being displayed.

ID: FR4

TITLE: Grab Data from Database

DESC: Be able to get the data from the database and read it. 

ID: FR5

TITLE: Create a graph

DESC: Use the data retrieved from the database and output it as a graph. 

ID: FR6

TITLE: User Login

Desc: Upon successful login, a user will be supplied an auth token to use in order to access the data API.

ID: FR7

TITLE: Auth Tokens

DESC: A unique auth token should be created and given to a user once they have successfully logged in. The token should last no longer than 90 minutes (subject to change) before expiring. The Auth tokens must be supplied in order to use our data API.
