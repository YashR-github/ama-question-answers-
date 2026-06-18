# ama-question-answers-

## 1. Adhikya Edammala: What is `blur` event?

A blur event occurs when an input element loses focus (e.g., the user clicks outside a text box).

## 2. Allanki VV Manikanta Sai: Return type of empty array

```javascript
typeof []
// Output: "object"
```

An empty array is still of type **object**.

## 3. Arpit Yadav: What do we use for pattern matching in SQL?

Use the `LIKE` operator with wildcards:

- `%` → matches any number of characters
- `_` → matches a single character

**Example:**

```sql
SELECT * FROM users WHERE name LIKE 'A%';
```

## 4. Boorle Sowmya Sri Lakshmi: What is `stopPropagation()`?

`stopPropagation()` prevents an event from propagating (bubbling or capturing) to parent elements.

## 5. Injamuri Arun Kumar: What is Postman?

Postman is an API testing tool used to send HTTP requests and inspect responses without writing frontend code.

## 7. M Harivardhan Reddy: Difference between `innerHTML` and `textContent`

- **`innerHTML`**: Gets/sets HTML content and parses HTML tags.
- **`textContent`**: Gets/sets only plain text; HTML tags are treated as text.

## 8. Md Musharaf: Difference between `readFile()` and `readFileSync()`

- **`readFile()`**: Asynchronous, non-blocking, uses a callback.
- **`readFileSync()`**: Synchronous, blocks execution until the file is completely read.

## 9. Naman Sharma: When does a Promise enter the fulfilled state?

A Promise becomes **fulfilled** when it successfully completes and `resolve()` is called.

## 10. Nayunipatruni Harsha Vardhan: What is HTTP and name some methods?

**HTTP (HyperText Transfer Protocol)** is the protocol used for communication between clients and servers.

**Common methods:**

- **GET**
- **POST**
- **PUT**
- **PATCH**
- **DELETE**

## 11. Parlapalli Sulochana: What is the use of `this` keyword in JavaScript?

`this` refers to the object that is currently executing the function or owns the method.

## 12. Rongala Vasu: What does `.catch()` in a Promise do?

`.catch()` handles errors or rejected promises.

**Example:**

```javascript
promise.catch(error => console.log(error));
```

## 13. Rovinpal Udupi: What is Promise chaining?

Promise chaining means using multiple `.then()` methods one after another, where each step uses the previous step's result.

## 14. Tumma Haritha: What is a client?

A **client** is a device or application that sends requests to a server and receives responses (e.g., a web browser).

## 15. Vikas Mehta: What are the different parts of an HTTP request?

1. **Request Line** (Method + URL + HTTP Version)
2. **Headers**
3. **Body** (optional, mainly for POST/PUT/PATCH)