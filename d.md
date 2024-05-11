You're on the right track with your C# records for representing the JSON data. Here's how you can use RestSharp to make a request to Google AI Studio:

**1. Install RestSharp:**

   ```bash
   Install-Package RestSharp
   ```

**2. Configure Authentication:**

   Google AI Studio likely uses OAuth 2.0 for authentication.  You'll need to:

   * **Create a Google Cloud Project:** [https://cloud.google.com/](https://cloud.google.com/)
   * **Enable the AI Platform APIs:** [https://console.cloud.google.com/apis](https://console.cloud.google.com/apis)
   * **Set up OAuth 2.0 credentials:** Follow Google's guide ([https://developers.google.com/identity/protocols/oauth2](https://developers.google.com/identity/protocols/oauth2)) to create credentials. You'll need to specify the correct scopes for the AI Platform APIs.

**3. Build the Request:**

   ```csharp
   using RestSharp;
   using RestSharp.Authenticators;
   // ... other using statements

   public class GoogleAIStudioClient
   {
       private readonly string _baseUrl = "https://aiplatform.googleapis.com/v1/"; // Replace with the actual base URL
       private readonly string _accessToken;

       public GoogleAIStudioClient(string accessToken)
       {
           _accessToken = accessToken;
       }

       public async Task<string> SendPrompt(PromptDto prompt)
       {
           var client = new RestClient(_baseUrl)
           {
               Authenticator = new OAuth2AuthorizationRequestHeaderAuthenticator(_accessToken, "Bearer")
           };

           // Determine the specific endpoint for sending prompts to AI Studio.
           var request = new RestRequest("projects/{project-id}/locations/{location}/studios/{studio-id}:predict", Method.Post);

           // Replace placeholders with your actual project ID, location, and studio ID
           request.AddUrlSegment("project-id", "your-project-id"); 
           request.AddUrlSegment("location", "your-location");
           request.AddUrlSegment("studio-id", "your-studio-id");

           request.AddJsonBody(prompt);

           var response = await client.ExecuteAsync(request);

           if (response.IsSuccessful)
           {
               return response.Content;
           }
           else
           {
               // Handle errors
               Console.WriteLine($"Error: {response.StatusCode} - {response.ErrorMessage}");
               throw new Exception($"Error sending prompt: {response.ErrorMessage}");
           }
       }
   }
   ```

**4. Using the Client:**

   ```csharp
   // Get your access token from your OAuth 2.0 flow
   string accessToken = GetAccessToken(); // Implement your access token retrieval logic

   var client = new GoogleAIStudioClient(accessToken);

   var prompt = new PromptDto
   {
       Contents = new List<ContentDto>()
       {
           new ContentDto { Role = "user", Parts = new List<PartDto> { new PartDto { Text = "1" } } },
           new ContentDto { Role = "model", Parts = new List<PartDto> { new PartDto { Text = "2" } } },
           new ContentDto { Role = "user", Parts = new List<PartDto> { new PartDto { Text = "3" } } }
       }
   };

   try
   {
       string responseContent = await client.SendPrompt(prompt);
       Console.WriteLine(responseContent);
   }
   catch (Exception ex)
   {
       Console.WriteLine($"An error occurred: {ex.Message}");
   }
   ```

**Explanation:**

* **Authentication:**  We're using `OAuth2AuthorizationRequestHeaderAuthenticator` from RestSharp to add the access token to the request header.
* **Request Setup:**  The code creates a POST request to the AI Studio prediction endpoint.  You'll need to obtain the correct base URL, project ID, location, and studio ID from Google AI Studio's documentation.
* **Serialization:** The `AddJsonBody` method serializes the `PromptDto` into JSON format for the request.
* **Error Handling:**  The code checks the response status code and handles potential errors.

**Important Notes:**

* **API Endpoint:**  The actual API endpoint you need to use might differ. Consult Google's documentation for the correct endpoint for sending prompts to your specific AI Studio service.
* **OAuth 2.0 Flow:** Implementing the full OAuth 2.0 flow, including obtaining and refreshing access tokens, is beyond the scope of this example. You'll need to adapt it based on your chosen authentication library and Google's instructions. 
* **Scopes:**  Ensure you request the appropriate OAuth 2.0 scopes during the authentication flow to have the necessary permissions to access the AI Platform APIs.

This comprehensive guide will help you build a secure app that interacts with Google AI Studio using RestSharp in C#.