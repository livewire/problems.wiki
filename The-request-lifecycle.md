Understanding Livewire's request lifecycle is the bedrock of your understanding of Livewire itself. Everything else hangs off of this.

I know this flowchart is verbose, but give it a read through, it really is the best description I could come up with.

```mermaid
sequenceDiagram
participant Server
participant Browser
Note right of Browser: User loads page
Browser->>Server: Standard HTTP request
activate Server
Note left of Server: Laravel renders page containing a Livewire component
Note left of Server: Livewire component renders itself as HTML <br/>and embeds a JSON snapshot of its state in the HTML
Server->>Browser: Standard HTTP response
deactivate Server
Note right of Browser: Browser renders page
Note right of Browser: Livewire's JavaScript initializes components on <br/>page and stores state in JavaScript runtime
Note right of Browser: User clicks a Livewire button on page
Note left of Browser: Livewire component's state snapshot is sent <br/>along with what action should be performed
Browser-->>Server: Ajax Request
activate Server
Note left of Server: Livewire component is created from state snapshot
Note left of Server: Livewire component handles action
Note left of Server: Livewire component is rendered to new HTML
Note left of Server: Livewire creates new state snapshot
Server-->>Browser: Ajax response
deactivate Server
Note left of Browser: Livewire component's new state snapshot is sent <br/>along with new HTML
Note right of Browser: Livewire's JavaScript stores new state snapshot
Note right of Browser: Livewire swaps the current component's HTML on <br/>the page with the new HTML from the server
```

Ok, now that you've seen the request lifecycle and have been exposed to the core mechanisms behind Livewire.

Here's a glossary of terms you need to understand to contribute to the core, or even hold a conversation about.

Term | Definition
--- | ---
**Initial Request** | The initial HTTP request that is made to Laravel to render the page containing Livewire components
**Initial Response** | The initial HTTP response from Laravel with the HTML for the entire page containing Livewire components
**Subsequent Request** | `renders`
**Subsequent Response** | `renders`
**Snapshot** | `renders`
**Checksum** | `renders`
**State** | `renders`
**Data** | `renders`
**Methods** | `renders`
**Metadata** | `renders`
**Diff** | `renders`
**Calls** | `renders`
**Mount** | `renders`
**Dehydrate** | `renders`
**Hydrate** | `renders`
**Apply Diff** | `renders`
**Make Calls** | `renders`
**Dom Diff** | `renders`
**Morph** | `renders`




