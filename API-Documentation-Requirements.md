# API Document Requirements


## Introduction

This document outlines the essential guidelines, standards, and expectations that serve as the foundation for developing robust and efficient Application Programming Interfaces (APIs). In an increasingly interconnected digital landscape, APIs play a pivotal role in enabling seamless communication between different software systems and applications.

The purpose of this document is to provide a comprehensive and structured overview of the key considerations and best practices involved in creating APIs that are reliable, secure, and user-friendly. Whether you are a developer, project manager, or stakeholder involved in the API development process, this document will serve as a valuable resource to ensure the successful design, implementation, and maintenance of APIs.

By adhering to the principles and recommendations outlined here, you will be equipped to create APIs that not only meet functional requirements but also align with industry standards and deliver an exceptional user experience. Whether you are embarking on a new API project or refining an existing one, this document will guide you through the essential elements of API development, empowering you to build interfaces that foster innovation, collaboration, and business growth.

So, let's dive into the world of API development and explore the strategies, concepts, and practices that will help you create APIs that stand the test of time and contribute to the success of your projects.

<div style="page-break-after: always"></div>

## Request and Response Format

In API development, understanding and defining clear request and response formats is crucial for effective communication between clients and the server. Consistent formatting ensures that data is transmitted accurately and interpreted correctly. This section outlines the considerations and best practices for structuring request and response formats.

### Request Formats

When designing the request format, consider the following guidelines:

1. **Content-Type Header:** Specify the `Content-Type` header in the request to indicate the format of the request body. Common formats include JSON (`application/json`) and XML (`application/xml`).
2. **Data Serialization:** Serialize the data in the request body according to the chosen format. JSON is widely used due to its simplicity and compatibility with most programming languages.
3. **Data Validation:** Implement data validation on the server side to ensure that incoming data adheres to the expected format and constraints. Respond with appropriate error codes for validation failures.

<div style="page-break-after: always"></div>

#### Request Headers

The backend system is expected to return the following response headers as part of the API endpoints' functionality:

**1. Content Type and Encoding:**

All API endpoints that involve a request body are required to accept data with the content type `application/json` and the `UTF-8 encoding`.

 **Example:**

```Bash
POST /api/resource
Content-Type: application/json; charset=utf-8

{
    "key": "value"
}
```

**2. Preferred Client Language:**

All API endpoints should be designed to accommodate the preferred language of the client. This language preference is determined by the `accept-language` request header.

 **Example:**

```sql
GET /api/resource
Accept-Language: en-US

```
**3. Asynchronous Task Processing:**

In cases where asynchronous task processing is outlined in the requirements, endpoint actions can be scheduled for asynchronous processing. This is achieved by including the `x-accept-async` value in the request header and setting it to `true`.

 **Example:**

```csharp
POST /api/async-task
x-accept-async: true

{
    "task": "do_something"
}

```

> :memo: **`Note:`** Please ensure that the backend system adheres to these specifications in order to maintain consistent API behavior and communication.

<div style="page-break-after: always"></div>

### Response Formats

For response formats, follow these best practices:

1. **Content-Type Header:** Set the `Content-Type` header in the response to indicate the format of the response body. Typically, this is `application/json` for JSON data.
2. **Consistent Structure:** Maintain a consistent structure for response objects across different endpoints. Include relevant metadata, data, and error details if applicable.
3. **Status Codes:** Use appropriate HTTP status codes to indicate the outcome of the request. Common codes include 200 for success, 400 for bad request, 401 for unauthorized access, and 500 for internal server error.
4. **Error Responses:** Design clear and informative error responses that include an error code, message, and possibly additional details. This helps clients understand issues and take appropriate actions.

#### Response Headers

The backend system is expected to include the following response headers as part of the API endpoints' responses:

**1. JSON Format and Content-Type:**

For all API endpoints that include a response body, the returned data must be in JSON format. The response header's `Content-Type` should be set to `application/json`.

 **Example:**

```css
HTTP/1.1 200 OK
Content-Type: application/json

{
    "key": "value"
}
```

**2. x-reference-id for Request Tracking:**

All API endpoints are required to include an `x-reference-id` value in the response header. This value should be present regardless of the response status. The purpose of this value is to facilitate the tracking of request logs within the logging system.

 **Example:**

```css
HTTP/1.1 200 OK
Content-Type: application/json
x-reference-id: ABC123XYZ456

{
    "message": "Request processed successfully."
}
```

> :memo: **`Note`:** By adhering to these guidelines, the backend system will consistently provide responses in the specified JSON format and enable efficient tracking of request logs using the `x-reference-id` value.

<div style="page-break-after: always"></div>

#### Response Codes

The application-level API responses are categorized into several response codes, each conveying a specific outcome of the request. These response codes guide the interaction between the client and the backend system:

##### **Successful Processing Response Codes**

* 200 - Request Completed Successfully:
This response indicates that the request has been successfully processed.

 **Example:**

```css
HTTP/1.1 200 OK
Content-Type: application/json

{
    "message": "Request processed successfully."
}
```

* 201 - New Record Created Successfully:
This response signifies that a new record has been successfully created as a result of the request.

 **Example:**

```css
HTTP/1.1 201 Created
Content-Type: application/json

{
    "message": "New record created successfully.",
    "record_id": 123
}
```

* 202 - Task Accepted for Asynchronous Processing:
This response acknowledges that the requested task has been accepted for asynchronous processing but is not yet completed.

 **Example:**

```css
HTTP/1.1 202 Accepted
Content-Type: application/json

{
    "message": "Task accepted for processing.",
    "task_id": "xyz456"
}
```

* 204 - Request Completed Successfully (No Response Body):
This response indicates successful processing with no response body.

 **Example:**

```css
HTTP/1.1 204 No Content
```

<div style="page-break-after: always"></div>

##### **Failed Processing Response Codes**

* 400 - Bad Request - Request Validation Failed:
This response signifies that the request failed due to validation issues.

 **Example:**

```css
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
    "error": "Invalid input data."
}
```

* 401 - Unauthenticated Request - User Can't Be Identified:
This response indicates that the user's authentication could not be verified.

 **Example:**

```css
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{
    "error": "Authentication failed."
}
```

* 403 - Unauthorized Request - User Does Not Have Permissions:
This response indicates that the authenticated user lacks the necessary permissions.

 **Example:**

```css
HTTP/1.1 403 Forbidden
Content-Type: application/json

{
    "error": "Permission denied."
}
```

* 404 - Record Not Found:
This response indicates that the requested record could not be found.

 **Example:**

```css
HTTP/1.1 404 Not Found
Content-Type: application/json

{
    "error": "Record not found."
}
```

* 409 - Concurrency Issue, Missing Dependency:
This response indicates a conflict due to a concurrency issue or a missing dependency.

 **Example:**

```css
HTTP/1.1 409 Conflict
Content-Type: application/json

{
    "error": "Concurrency issue: missing dependency."
}
```

* 429 - Too Many Requests - Application Level Request Rate Limiting:
This response indicates that the application has reached its request rate limit.

 **Example:**

```css
HTTP/1.1 429 Too Many Requests
Content-Type: application/json

{
    "error": "Request rate limit exceeded."
}
```

<div style="page-break-after: always"></div>

##### **Fatal Response Codes**

* 500 - Unhandled Error:
This response indicates an unhandled error at the server side.

 **Example:**

```css
HTTP/1.1 500 Internal Server Error
Content-Type: application/json

{
    "error": "Internal server error."
}
```

* 503 - Service Not Ready to Accept Requests:
This response indicates that the service is temporarily unavailable to process requests.

 **Example:**

```css
HTTP/1.1 503 Service Unavailable
Content-Type: application/json

{
    "error": "Service temporarily unavailable."
}
```

> :memo:**`Note`**: By incorporating these response codes in your API interactions, both the client and the backend system can effectively communicate the status and outcome of requests.

<div style="page-break-after: always"></div>

## Endpoint Verbs

This section outlines the various HTTP verbs and their associated functionalities in the API, along with acceptable response codes and message structures.

###  Get

The `GET` verb is used to retrieve data from the API. The body of the response message contains either the requested resource details or error information, based on the response status code. Acceptable [response codes](##response-codes) for `GET` requests are 200, 400, 401, 403, and 429

>  ## Comment :bulb:
>The original document lacks certain sections that should be included in the documentation. Sections such as `Getting Started`, `Authentication and Authorization`, `Testing and Validation`, `Versioning`, `Performance Optimization`, and `Deployment`. Also I think the following sections should be added as well: 

* Best Practices
* API Design
* References 

>There should be a detailed documentation for each section (This will allow linking from the general documentation to a specific topic). E.g, when writing the `Testing and Validation` section in this document, I will link to a detailed separate documentation covering `Testing and Validation` etc.