# Technical Documentation: Configuration Parsing System

## 1. Overview
The configuration parsing system is the entry point of the **WebServ** project. It translates a raw `.conf` file into a hierarchical tree of C++ objects. The architecture relies on three pillars: **Lexing**, **Parsing**, and the **Command Pattern** (Dispatcher).

---

## 2. Data Modeling: The `AConfig` Abstraction

### Purpose
In a web server configuration, many directives (e.g., `root`, `index`, `client_max_body_size`) are valid in multiple contexts (both `server` and `location` blocks). To avoid code duplication and enable polymorphism, the system uses an abstract base class.

### Class Hierarchy
* **`AConfig` (Abstract Base Class)**: Defines the common interface and storage for shared directives.
* **`ConfigServer`**: Extends `AConfig` with server-specific data (listen ports, server names) and a collection of child `ConfigLocation` objects.
* **`ConfigLocation`**: Extends `AConfig` with route-specific logic (URI prefix, CGI, allowed methods).

> **Polymorphism Benefit**: Handlers receive a reference to `AConfig`. This allows the same parsing logic to update either a `ConfigServer` or a `ConfigLocation` transparently, depending on the current context.

---

## 3. The Parsing Engine: `parseBlock`

### Functionality
`parseBlock` is the primary processing loop. Its role is to iterate through a sequence of tokens until it encounters a termination symbol (the closing brace `}`).

### Logic Flow
1.  **Token Identification**: Evaluates the current token type.
2.  **Dispatch**: If the token is a `WORD`, the parser queries a **Dispatcher Map** (a `std::map<std::string, Handler>`).
3.  **Execution**:
    * If a match is found, the associated **Handler** function is executed.
    * If no match is found, a `ConfigException` is raised for an unknown directive.
4.  **Iterator Management**: The iterator is advanced based on the handler's requirements, moving to the next potential directive.


### Life Cycle of a Block Parsing
1.  **Discovery**: A specialized handler (e.g., `handleLocation`) is triggered by the parent `parseBlock`.
2.  **Instantiation**: The handler creates a new child object (`ConfigLocation`).
3.  **Recursion**: The handler calls `parseBlock` again, passing the **new child object** as the current configuration context.
4.  **Encapsulation**: Once the child `parseBlock` returns (after hitting `}`), the parent handler attaches the fully populated child object to the parent `ConfigServer`.

---

## 5. Directive Handlers

Each directive has a dedicated handler responsible for two tasks: **Syntactic Validation** and **Data Conversion**.

| Handler | Responsibility | Validation Scope |
| :--- | :--- | :--- |
| `handleListen` | Parses ports and IP addresses. | Range 0-65535, valid IPv4 format. |
| `handleClientMax` | Converts size strings (e.g., 10M, 1K). | Positive integers, valid units (K, M, G). |
| `handleErrorPage` | Maps HTTP codes to file paths. | Range 300-599,

## 6. Error Reporting & Traceability

To ensure high maintainability, the parser integrates line-tracking from the **Lexing phase**.

* **Token Metadata**: Every token carries a `line` attribute captured during tokenization.
* **Exception Context**: The `ErrorException` class captures both the error message and the line number, providing meaningful feedback:  
    `CONFIG ERROR (line 15): Unknown directive "proxy_pass"`

---

## 7. Implementation Example: The Dispatcher Map

```cpp
// Initialization in ConfigParser Constructor
_handlers["root"] = &ConfigParser::handleRoot;
_handlers["index"] = &ConfigParser::handleIndex;
_handlers["location"] = &ConfigParser::handleLocation;

// Usage within parseBlock
std::map<std::string, Handler>::iterator it_handler = _handlers.find(token.value);
if (it_handler != _handlers.end()) {
    (this->*(it_handler->second))(it, end, current_config);
}
```
