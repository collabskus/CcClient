# 💾 CommonCrawl DotNet Client

A lean, cross-platform .NET 10 console application for querying the **Common Crawl Index Server** and retrieving raw web content.

This project is structured to minimize external dependencies, relying primarily on core .NET framework libraries to achieve maximum simplicity, speed, and testability without the need for mocking frameworks.

-----

## ✨ Features

  * **CDX Index Query:** Search the Common Crawl URL index by URL or hostname.
  * **Minimal Dependencies:** Focus on core .NET libraries (`System.Net.Http`, `System.Text.Json`).
  * **No Mocking Frameworks:** Designed with a clean, decoupled architecture for easy unit testing using pure xUnit assertions.
  * **Cross-Platform:** Built on .NET 10, compatible with Windows, Linux, and macOS.
  * **WARC Record Retrieval:** Constructs and executes **HTTP Range** requests to efficiently download only the relevant compressed WARC record bytes.

-----

## 🛠️ Project Structure

The solution (`.sln`) is divided into three projects to maintain separation of concerns:

| Project Name | Type | Description |
| :--- | :--- | :--- |
| `CcClient.Console` | Console Application (`.csproj`) | Handles user input, output formatting, and application startup. It acts as the **front-end**. |
| `CcClient.Core` | Class Library (`.csproj`) | Contains the core business logic, including HTTP communication, data parsing, and model definitions. It contains the **actual work**. |
| `CcClient.Tests` | XUnit Test Project (`.csproj`) | Houses the unit tests for the `CcClient.Core` logic, using xUnit without external mocking libraries. |

-----

## 🏗️ Design Philosophy for Testability

To avoid external mocking frameworks, the `CcClient.Core` project adheres to the following principles:

### 1\. Dependency Inversion via Interfaces

All external dependencies (like fetching data via `HttpClient` or determining the current Common Crawl index name) are abstracted behind **simple interfaces**.

  * `CcClient.Core` defines interfaces such as `IIndexProvider` and `IContentFetcher`.
  * The business logic within `CcClient.Core` only depends on these interfaces.

### 2\. Mocking-Free Unit Testing

The `CcClient.Tests` project implements the required interfaces using **simple, concrete test doubles** (manual stubs or fakes) that return predictable, hardcoded data.

  * **Example:** A test class like `FakeIndexProvider` implements `IIndexProvider` and always returns a predetermined JSON string, allowing the business logic to be tested purely on its parsing and transformation capabilities.

This method keeps the dependencies at a minimum and ensures the tests are robust against changes in external mocking libraries.

-----

## 🚀 Getting Started

### Prerequisites

  * **.NET SDK 10.0** (or later)
  * A preferred IDE (Visual Studio, VS Code, JetBrains Rider) or the command line.

### Build and Run

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/[your-username]/CcClient.git
    cd CcClient
    ```
2.  **Restore Dependencies:**
    ```bash
    dotnet restore
    ```
3.  **Run the Console Application:**
    ```bash
    dotnet run --project CcClient.Console
    ```

### Run Tests

To execute the unit tests and confirm all core logic works as expected:

```bash
dotnet test CcClient.Tests
```

-----

## 🔗 Common Crawl Information

The current Common Crawl Index Server base URL is: `https://index.commoncrawl.org/`

The latest crawl name is typically structured as `CC-MAIN-YYYY-WW`, where `WW` is the week number.

  * **Latest Crawl Name (as of November 2025):** `CC-MAIN-2025-43`
