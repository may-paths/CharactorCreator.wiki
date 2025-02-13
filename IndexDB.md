IndexedDB Guide
IndexedDB is a low-level, NoSQL database that allows you to store large amounts of structured data in the browser. It is ideal for applications that require offline functionality, large data storage, or advanced querying capabilities.

Table of Contents
[What is IndexedDB?](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#what-is-indexeddb)

[Key Features](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#key-features)

[Use Cases](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#use-cases)

[Basic Concepts](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#basic-concepts)

[Database](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#database)

[Object Store](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#object-store)

[Indexes](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#indexes)

[Transactions](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#transactions)

[Getting Started](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#getting-started)

[Opening a Database](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#opening-a-database)

[Creating an Object Store](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#creating-an-object-store)

[Adding Data](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#adding-data)

[Retrieving Data](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#retrieving-data)

[Updating Data](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#updating-data)

[Deleting Data](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#deleting-data)

[Advanced Features](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#advanced-features)

[Querying with Indexes](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#querying-with-indexes)

[Using Cursors](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#using-cursors)

[Handling Errors](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#handling-errors)

[Limitations](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#limitations)

[Browser Support](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#browser-support)

[Resources](https://chat.deepseek.com/a/chat/s/bb16a465-c268-4d22-aec0-855423dbbdd1#resources)

What is IndexedDB?
IndexedDB is a browser-based database that allows you to store and retrieve structured data. Unlike Local Storage, which is limited to key-value pairs and small data sizes, IndexedDB supports:

Large amounts of data (up to 50% of disk space in some browsers).

Complex data structures (e.g., objects, arrays).

Advanced querying and indexing.

Key Features
Persistence: Data persists even after the browser is closed.

Asynchronous: Operations are non-blocking and use event listeners or promises.

Transactions: Supports atomic operations for data integrity.

Indexes: Allows efficient querying and sorting of data.

Large Storage: Can store significantly more data than Local Storage.

Use Cases
Offline-first web applications.

Progressive Web Apps (PWAs).

Applications requiring large-scale client-side storage.

Applications needing advanced querying or indexing.

Basic Concepts
Database
A database is the top-level container for your data.

Each database has a name and a version.

You can create multiple databases, but they are scoped to the origin (protocol + domain + port).

Object Store
An object store is similar to a table in a relational database.

It holds key-value pairs where the value can be a complex object.

You can define a key path (e.g., id) or use auto-incrementing keys.

Indexes
Indexes allow you to query data efficiently.

You can create indexes on specific properties of the objects in an object store.

Transactions
Transactions ensure data integrity by grouping operations into atomic units.

Transactions can be read-only or read-write.

Getting Started
Opening a Database
javascript
Copy
const request = indexedDB.open('MyDatabase', 1);

request.onupgradeneeded = (event) => {
  const db = event.target.result;
  // Create object stores and indexes here
};

request.onsuccess = (event) => {
  const db = event.target.result;
  // Use the database here
};

request.onerror = (event) => {
  console.error('Error opening database:', event.target.error);
};
Creating an Object Store
javascript
Copy
request.onupgradeneeded = (event) => {
  const db = event.target.result;
  const store = db.createObjectStore('users', { keyPath: 'id', autoIncrement: true });
  store.createIndex('name', 'name', { unique: false });
};
Adding Data
javascript
Copy
const transaction = db.transaction('users', 'readwrite');
const store = transaction.objectStore('users');
store.add({ name: 'John', age: 30 });
Retrieving Data
javascript
Copy
const transaction = db.transaction('users', 'readonly');
const store = transaction.objectStore('users');
const request = store.get(1); // Get record with key = 1

request.onsuccess = () => {
  console.log(request.result); // { id: 1, name: 'John', age: 30 }
};
Updating Data
javascript
Copy
const transaction = db.transaction('users', 'readwrite');
const store = transaction.objectStore('users');
store.put({ id: 1, name: 'John', age: 31 }); // Update record with key = 1
Deleting Data
javascript
Copy
const transaction = db.transaction('users', 'readwrite');
const store = transaction.objectStore('users');
store.delete(1); // Delete record with key = 1
Advanced Features
Querying with Indexes
javascript
Copy
const transaction = db.transaction('users', 'readonly');
const store = transaction.objectStore('users');
const index = store.index('name');
const request = index.get('John');

request.onsuccess = () => {
  console.log(request.result); // { id: 1, name: 'John', age: 30 }
};
Using Cursors
javascript
Copy
const transaction = db.transaction('users', 'readonly');
const store = transaction.objectStore('users');
const request = store.openCursor();

request.onsuccess = (event) => {
  const cursor = event.target.result;
  if (cursor) {
    console.log(cursor.value); // Process each record
    cursor.continue();
  }
};
Handling Errors
Always handle errors to ensure your application runs smoothly:

javascript
Copy
request.onerror = (event) => {
  console.error('Error:', event.target.error);
};
Limitations
Complex API: IndexedDB has a steeper learning curve compared to Local Storage.

Asynchronous: Requires working with callbacks or promises.

Browser Support: While widely supported, some older browsers may have limited or no support.

Browser Support
IndexedDB is supported in all modern browsers, including:

Chrome

Firefox

Safari

Edge

Opera

For older browsers, consider using a polyfill like [indexedDBShim](https://github.com/axemclion/IndexedDBShim).

Resources
[MDN Web Docs: IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)

[Google Developers: Working with IndexedDB](https://developers.google.com/web/ilt/pwa/working-with-indexeddb)

[IndexedDB API Reference](https://w3c.github.io/IndexedDB/)
