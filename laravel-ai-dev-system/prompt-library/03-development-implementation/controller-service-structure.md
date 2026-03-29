# Controller + Service Structure

## What This Does
AI generates a clean, properly separated controller and service class pair. The controller stays thin and delegates to the service, which holds all the business logic. Clean separation, easy to test.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need a clean controller and service pair for a feature. Here's what I need:

**Feature name:** [[EXAMPLE: Product Search and Filtering]]

**What it does:** [[EXAMPLE: The controller receives search and filter requests from users. The service handles searching products by name or SKU, filtering by category/price range/availability, sorting by relevance or price, and returning paginated results.]]

**Controller methods needed:** [[EXAMPLE: index() accepts filters and returns a view with results, search() handles AJAX search requests, show() displays a single product detail page]]

**Service methods needed:** [[EXAMPLE: search(keyword) returns matching products, filter(category, priceMin, priceMax) applies filters, sort(field, direction) orders results, paginate(perPage) handles pagination]]

**Dependencies:** [[EXAMPLE: Product model, Category model, a SearchEngine service for advanced full-text searches]]

**Return types:** [[EXAMPLE: Controller index() returns a View, search() returns JSON, show() returns a View. Service methods return Collection or LengthAwarePaginator.]]

Generate the service class with all search, filter, sort logic, then the controller that uses it. Make type hints clear and add docblocks. Keep the controller thin — all logic belongs in the service.

---

## Quick Example
> Here is a fully filled-in version of the prompt above with all [[EXAMPLE]] parts replaced by realistic values.

I need a clean controller and service pair for a feature. Here's what I need:

**Feature name:** Product Search and Filtering

**What it does:** The controller receives search and filter requests from users. The service handles searching products by name or SKU, filtering by category/price range/availability, sorting by relevance or price, and returning paginated results.

**Controller methods needed:** index() accepts filters and returns a view with results, search() handles AJAX search requests, show() displays a single product detail page

**Service methods needed:** search(keyword) returns matching products, filter(category, priceMin, priceMax) applies filters, sort(field, direction) orders results, paginate(perPage) handles pagination

**Dependencies:** Product model, Category model, a SearchEngine service for advanced full-text searches

**Return types:** Controller index() returns a View, search() returns JSON, show() returns a View. Service methods return Collection or LengthAwarePaginator.

Generate the service class with all search, filter, sort logic, then the controller that uses it. Make type hints clear and add docblocks. Keep the controller thin — all logic belongs in the service.
