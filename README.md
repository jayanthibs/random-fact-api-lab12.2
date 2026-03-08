## Reflection Questions

#### Why was it important to re-format the data from the Useless Facts API before sending it to your own client? What are the benefits of an API providing a clean, minimal response?

Re-formatting data from the Useless Facts API was important so the client receives only the necessary information in a consistent format, without extra fields or nested data that aren’t needed. This makes the client-side code simpler, cleaner, and easier to maintain. Providing a clean, minimal API response also reduces the amount of data transferred, improving performance, and ensures the client doesn’t have to filter or process unnecessary information. Overall, it makes the API more efficient, easier to work with, and less prone to errors.

#### In the catch block, why is it better to send a generic error message to the client instead of the actual error object from axios?

It’s better to send a generic error message to the client in the catch block because the actual error object from Axios may contain sensitive information about the server, API keys, or internal paths. Exposing these details could be a security risk. A generic message like "Something went wrong, please try again" informs the client that an error occurred without revealing internal details, keeping the server safe while still allowing the client to handle the error gracefully.

#### How might you modify this application to get a fact in a different language if the external API supported it (e.g., with a query parameter like ?language=de)?

We can modify the app to get a fact in another language by adding a language query parameter to the API request. For example, let the client send ?language=de and append it to the Axios request URL. This way, the server fetches facts in the requested language if the external API supports it.

#### Example:

client: http://localhost:1992/api/fun-fact?language=en

````bash
app.get("/api/fun-fact", async (req, res) => {
    const { language } = req.query;
    let response;
    if (language) {
      response = await jsonClient.get(
        `/api/v2/facts/random?language=${language}`,
      );
    } else {
      response = await jsonClient.get("/api/v2/facts/random");
    }
    const text = {
      fact: response.data.text,
    };
    res.json(text);
});
````
