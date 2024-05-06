# Firebase Cloud Functions

This application uses Firebase Cloud Functions to delegate some computing tasks to the server, mainly for interacting with the database, as well as retrieve data from the Spotify API.

## Accessing the Database with Cloud Functions

Firebase Cloud Functions are utilized in this application to interact with the Firebase Realtime Database (RTDB). This section outlines how cloud functions are employed to retrieve and manipulate data in the database.

### Retrieving Posts

One of the primary functionalities of our cloud functions is to retrieve posts from the database. We have a cloud function named `getPosts` which accepts various query parameters to tailor the returned posts.

#### Query Parameters

- **single**: If set to `true`, only the posts belonging to a specific user are retrieved.
- **userId**: The unique identifier of the user whose posts are to be fetched.
- **replies**: If set to `true`, retrieves the replies to a specific post.
- **postId**: The identifier of the post for which replies are to be fetched.

#### Function Logic

- The function first checks the provided parameters and ensures that essential parameters are present.
- If `single` is set to `true`, it retrieves posts belonging only to the specified user.
- If `replies` is set to `true`, it retrieves replies to a specific post.
- If neither `single` nor `replies` is specified, it retrieves posts from users that the specified user is following.
- The function logs relevant information during execution and handles errors gracefully.

### Finding Close Users

Another functionality provided by our cloud functions is finding users with usernames similar to a given search term. This is achieved using the Levenshtein distance algorithm.

#### Algorithm Used

- We utilize the Levenshtein distance algorithm to calculate the similarity between the search term and usernames in the database.
- This allows for flexibility in searching, accommodating for misspellings or slight variations in the search term.

#### Function Logic

- The cloud function `getCloseUsers` accepts a search term as a query parameter.
- It retrieves all usernames from the database and calculates their similarity to the search term using the Levenshtein distance.
- Users with usernames closely matching the search term are returned as results.
- The function logs relevant information and handles errors appropriately.

## Using Firebase Environmental Variables

In addition to database interactions, Firebase Cloud Functions also utilize environmental variables for configuration and sensitive information management. This section explains how to use Firebase environmental variables effectively.

### Configuration

- Firebase environmental variables are used to store configuration parameters such as API keys and database URLs.
- These variables are accessed within cloud functions to ensure secure and configurable behavior.

### Best Practices

- It is recommended to manage environmental variables securely, avoiding hardcoding sensitive information directly into the codebase.
- Firebase provides tools for managing environmental variables both locally and in production environments.
- Developers should be cautious when handling environmental variables to prevent accidental exposure of sensitive information.

## Spotify API Functions

These cloud functions interact with the Spotify API to retrieve various information such as access tokens, new releases, artist data, and search results.

### Getting Spotify Access Token

The `getSpotifyToken` function retrieves an access token from the Spotify API using client credentials.

#### Function Logic

- Fetches client ID and client secret from Firebase environment variables.
- Prepares a request body with grant type, client ID, and client secret.
- Sends a POST request to the Spotify API token endpoint.
- Retrieves and returns the access token.

### Retrieving New Releases

The `returnNewReleases` function fetches information about new releases from the Spotify API.

#### Function Logic

- Accepts an access token as a query parameter.
- Constructs a request to the Spotify API endpoint for new releases.
- Sends a GET request with the access token in the authorization header.
- Parses the response and returns relevant album information.

### Getting Artist Data

The `getArtistData` function retrieves information about a specific artist, including their top tracks and albums.

#### Function Logic

- Accepts an access token and artist ID as query parameters.
- Constructs requests to fetch information about the artist, their top tracks, and albums.
- Parses the responses and returns a combined object containing albums and artist details.

### Searching Spotify

The `searchSpotify` function allows users to search for artists on Spotify.
[View `searchSpotify` function in index.js](https://github.com/ZachAlba/305_Project/blob/main/tools/index.js#L401-L463)

#### Function Logic

- Accepts an access token and artist name as query parameters.
- Constructs a search query URL for the Spotify API.
- Sends a GET request to the search endpoint.
- Parses the response and returns relevant artist information.


