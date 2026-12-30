# Reference
<details><summary><code>client.search() -> SearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Searches visible boxes, contacts, and organizations by query, or visible boxes by exact name. Exactly one of query or name must be provided.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.search(
    SearchRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `Optional<String>` — Exact box name to search for.
    
</dd>
</dl>

<dl>
<dd>

**page:** `Optional<Integer>` — Zero-based page number.
    
</dd>
</dl>

<dl>
<dd>

**pipelineKey:** `Optional<List<String>>` — Pipeline keys to constrain the search to.
    
</dd>
</dl>

<dl>
<dd>

**query:** `Optional<String>` — Full-text query to search across boxes, contacts, and organizations.
    
</dd>
</dl>

<dl>
<dd>

**stageKey:** `Optional<List<String>>` — Stage keys to constrain the search to.
    
</dd>
</dl>

<dl>
<dd>

**teamKey:** `Optional<List<String>>` — Team keys to constrain the search to.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## API Keys
<details><summary><code>client.apiKeys.getApiKeys() -> List&amp;lt;ApiKey&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists API keys owned by the current user
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.apiKeys().getApiKeys(
    GetApiKeysRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `Optional<Integer>` — Number of items to return.
    
</dd>
</dl>

<dl>
<dd>

**page:** `Optional<Integer>` — Zero-based page number
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apiKeys.createApiKey() -> ApiKey</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates an API key for the current user
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.apiKeys().createApiKey(
    CreateApiKeyRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `Optional<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apiKeys.deleteApiKey(apiKeyKey) -> OperationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes an API key by key
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.apiKeys().deleteApiKey(
    "apiKeyKey",
    DeleteApiKeyRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**apiKeyKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Boxes
<details><summary><code>client.boxes.getBox(boxKey) -> Box</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a box by key, including its custom fields, linked records and activity statistics.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.boxes().getBox(
    "boxKey",
    GetBoxRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**boxKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.boxes.updateBox(boxKey, request) -> Box</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Applies the supplied properties to a box. Omitted or null properties leave values unchanged.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.boxes().updateBox(
    "boxKey",
    BoxUpdateBody
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**boxKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**overrideValidator:** `Optional<Boolean>` — Override blocking box validation rules when the current user has permission.
    
</dd>
</dl>

<dl>
<dd>

**notes:** `Optional<String>` — Box notes. An empty string clears the notes.
    
</dd>
</dl>

<dl>
<dd>

**stageKey:** `Optional<String>` — Stage key in the pipeline. Omit to keep the current or default stage.
    
</dd>
</dl>

<dl>
<dd>

**fields:** `Optional<Map<String, Optional<BoxFieldInput>>>` — Custom field values keyed by field key. Null entries leave fields unchanged.
    
</dd>
</dl>

<dl>
<dd>

**assignedTo:** `Optional<List<AssigneeInput>>` — Replaces the list of users in the box's Assigned To column. Identify each user by userKey or email. Send [] to clear all assignees. Omit to assign the creator on create or keep the current assignees on update.
    
</dd>
</dl>

<dl>
<dd>

**linkedBoxKeys:** `Optional<List<String>>` — Linked boxes. An empty list removes all links.
    
</dd>
</dl>

<dl>
<dd>

**followerKeys:** `Optional<List<String>>` — Users following the box. An empty list removes all followers.
    
</dd>
</dl>

<dl>
<dd>

**contacts:** `Optional<List<BoxContactLinkBody>>` — Contacts linked to the box. An empty list removes all contacts.
    
</dd>
</dl>

<dl>
<dd>

**organizations:** `Optional<List<BoxOrganizationLinkBody>>` — Organizations linked to the box. An empty list removes all organizations.
    
</dd>
</dl>

<dl>
<dd>

**name:** `Optional<String>` — Box name. Empty or omitted values leave the name unchanged.
    
</dd>
</dl>

<dl>
<dd>

**pipelineKey:** `Optional<String>` — Destination pipeline key when moving a box.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.boxes.deleteBox(boxKey) -> OperationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a box and all of its contents. Leaves linked boxes, contacts and orgs untouched.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.boxes().deleteBox(
    "boxKey",
    DeleteBoxRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**boxKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.boxes.listBoxFields(boxKey) -> List&amp;lt;BoxField&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the box's custom field values in pipeline field order. Unset values are omitted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.boxes().listBoxFields(
    "boxKey",
    ListBoxFieldsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**boxKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.boxes.updateFields(boxKey, request) -> List&amp;lt;BoxField&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sets the supplied custom fields. Null or omitted values clear fields. Date values in this legacy response are epoch-millisecond strings.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.boxes().updateFields(
    "boxKey",
    UpdateFieldsRequest
        .builder()
        .body(
            Arrays.asList(
                BoxFieldBatchUpdateBody
                    .builder()
                    .key("key")
                    .build()
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**boxKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**overrideValidator:** `Optional<Boolean>` — Override blocking box validation rules when the current user has permission.
    
</dd>
</dl>

<dl>
<dd>

**request:** `List<BoxFieldBatchUpdateBody>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.boxes.getBoxField(boxKey, fieldKey) -> BoxField</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one custom field value from a box. An unset value is omitted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.boxes().getBoxField(
    "boxKey",
    "fieldKey",
    GetBoxFieldRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**boxKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**fieldKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.boxes.updateField(boxKey, fieldKey, request) -> BoxField</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sets a custom field value. Omit value or send null to clear the field.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.boxes().updateField(
    "boxKey",
    "fieldKey",
    BoxFieldUpdateBody
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**boxKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**fieldKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**overrideValidator:** `Optional<Boolean>` — Override blocking box validation rules when the current user has permission.
    
</dd>
</dl>

<dl>
<dd>

**value:** `Optional<BoxFieldUpdateBodyValue>` — Field value. Omit or use null to clear the field.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.boxes.getBoxMarkdown(boxKey) -> String</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the box as one markdown document: an overview, its columns, contacts, organizations, linked boxes, tasks and pipeline, followed by its timeline. Email attachments and files in the timeline carry a download link when Streak can serve the file. Drive folders and forms never have one. A Drive link downloads Google Docs, Slides and Drawings as PDF and Google Sheets as XLSX, and returns HTTP 413 for a file larger than 25 MB. Anyone with a link can download the file without signing in, for 48 hours after this response. Every timestamp is ISO-8601 UTC. The document's structure is best-effort and may change; use the JSON endpoints for a stable contract.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.boxes().getBoxMarkdown(
    "boxKey",
    GetBoxMarkdownRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**boxKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**maxTokens:** `Optional<Integer>` — A token cap for the entire document, counted with OpenAI's o200k_base encoding. It covers the box sections first, then uses the remaining tokens for the timeline. A marker shows where entries were left out. If the box does not fit under the cap, a 400 error shows the minimum it needs. Omit the cap to return the full box.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.boxes.getRecentBoxes() -> BoxListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns boxes recently viewed by the current user, most recently viewed first. Only accessible boxes are returned, so permission filtering may reduce the number of results. Limits above 20 are clamped to 20.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.boxes().getRecentBoxes(
    GetRecentBoxesRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `Optional<Integer>` — Number of items to return. Default: 5, Maximum: 20
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.boxes.getTrendingBoxes() -> TrendingBoxListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns accessible boxes viewed by teammates in the last seven days, ordered by the number of distinct viewers. The current user's views are excluded. Limits above 20 are clamped to 20.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.boxes().getTrendingBoxes(
    GetTrendingBoxesRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `Optional<Integer>` — Number of items to return. Default: 10, Maximum: 20
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.boxes.getTimeline(boxKey) -> BoxTimeline</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns activity visible to the current user. Items are newest first by default. Replies and attachments are grouped under their parent. Use nextPage alone to continue a page with the same filters and order.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.boxes().getTimeline(
    "boxKey",
    GetTimelineRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**boxKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**direction:** `Optional<GetTimelineRequestDirection>` — Chronological order: Descending (default) or Ascending, case insensitive.
    
</dd>
</dl>

<dl>
<dd>

**filters:** `Optional<String>` — JSON array of activity filters: CALL_LOGS, COMMENTS, FILES, EMAILS, HANGOUTS_CHAT, MEETING_NOTES, CALENDAR_EVENTS, NEWSFEED_BOX_CREATION_MOVE, NEWSFEED_BOX_EDIT, AGENT_RUNS. Omit for all supported activity; an empty array returns none.
    
</dd>
</dl>

<dl>
<dd>

**nextPage:** `Optional<String>` — Opaque continuation token returned as nextPage. It preserves the original limit, direction, start, and filters. Send it without those other parameters.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` — Number of items to return. Default: 100000
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.boxes.listContactBoxes(contactKey) -> BoxListResponseWithPaging</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns accessible boxes linked to a contact. Pass the returned cursor to continue. hasNextPage indicates whether a continuation cursor is available, even if permission filtering leaves the results empty.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.boxes().listContactBoxes(
    "contactKey",
    ListContactBoxesRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**contactKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — Cursor returned by the previous response. Omit or leave empty to start from the beginning.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.boxes.listOrganizationBoxes(organizationKey) -> BoxListResponseWithPaging</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns accessible boxes linked to an organization. Pass the returned cursor to continue. hasNextPage indicates whether a continuation cursor is available, even if permission filtering leaves the results empty.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.boxes().listOrganizationBoxes(
    "organizationKey",
    ListOrganizationBoxesRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — Cursor returned by the previous response. Omit or leave empty to start from the beginning.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.boxes.listBoxes(pipelineKey) -> BoxListResponseWithPaging</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns boxes the current user can read in a pipeline. Omit limit to return all matching boxes. Pagination is applied before permission filtering.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.boxes().listBoxes(
    "pipelineKey",
    ListBoxesRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**assignedToKey:** `Optional<String>` — Only return boxes assigned to this user. Assigned-only access always limits results to the current user.
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `Optional<ListBoxesRequestSortBy>` — Sort order; defaults to creationTimestamp.
    
</dd>
</dl>

<dl>
<dd>

**stageKey:** `Optional<String>` — Only return boxes in this stage.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` — Number of items to return. Maximum: 1000
    
</dd>
</dl>

<dl>
<dd>

**page:** `Optional<Integer>` — Zero-based page number
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.boxes.createBox(pipelineKey, request) -> Box</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a box in the specified pipeline
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.boxes().createBox(
    "pipelineKey",
    BoxCreateBody
        .builder()
        .name("name")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**overrideValidator:** `Optional<Boolean>` — Override blocking box validation rules when the current user has permission.
    
</dd>
</dl>

<dl>
<dd>

**notes:** `Optional<String>` — Box notes. An empty string clears the notes.
    
</dd>
</dl>

<dl>
<dd>

**stageKey:** `Optional<String>` — Stage key in the pipeline. Omit to keep the current or default stage.
    
</dd>
</dl>

<dl>
<dd>

**fields:** `Optional<Map<String, Optional<BoxFieldInput>>>` — Custom field values keyed by field key. Null entries leave fields unchanged.
    
</dd>
</dl>

<dl>
<dd>

**assignedTo:** `Optional<List<AssigneeInput>>` — Replaces the list of users in the box's Assigned To column. Identify each user by userKey or email. Send [] to clear all assignees. Omit to assign the creator on create or keep the current assignees on update.
    
</dd>
</dl>

<dl>
<dd>

**linkedBoxKeys:** `Optional<List<String>>` — Linked boxes. An empty list removes all links.
    
</dd>
</dl>

<dl>
<dd>

**followerKeys:** `Optional<List<String>>` — Users following the box. An empty list removes all followers.
    
</dd>
</dl>

<dl>
<dd>

**contacts:** `Optional<List<BoxContactLinkBody>>` — Contacts linked to the box. An empty list removes all contacts.
    
</dd>
</dl>

<dl>
<dd>

**organizations:** `Optional<List<BoxOrganizationLinkBody>>` — Organizations linked to the box. An empty list removes all organizations.
    
</dd>
</dl>

<dl>
<dd>

**name:** `String` — Name of the new box. Must not be empty.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.boxes.batchDeleteBoxes(pipelineKey, request) -> OperationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes the supplied boxes and their related records. Duplicate keys and missing boxes are ignored.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.boxes().batchDeleteBoxes(
    "pipelineKey",
    BatchDeleteBoxesRequest
        .builder()
        .body(
            Arrays.asList("string")
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `List<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.boxes.batchGetBoxes(pipelineKey, request) -> BoxListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns boxes for the supplied keys. Missing or inaccessible boxes are omitted. All boxes must belong to the pipeline in the URL
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.boxes().batchGetBoxes(
    "pipelineKey",
    BatchGetBoxesRequest
        .builder()
        .body(
            Arrays.asList("string")
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `List<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.boxes.batchUpdateBoxes(pipelineKey, request) -> BoxListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the supplied boxes in a pipeline. Every box must exist and be editable by the current user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.boxes().batchUpdateBoxes(
    "pipelineKey",
    BatchUpdateBoxesRequest
        .builder()
        .body(
            Arrays.asList(
                BoxBatchUpdateBody
                    .builder()
                    .boxKey("boxKey")
                    .build()
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**overrideValidator:** `Optional<Boolean>` — Override blocking box validation rules when the current user has permission.
    
</dd>
</dl>

<dl>
<dd>

**request:** `List<BoxBatchUpdateBody>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users
<details><summary><code>client.users.getCurrentUser() -> User</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns information about the currently authenticated user
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.users().getCurrentUser();
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.getUser(userKey) -> User</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns information about a specific user by their key
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.users().getUser(
    "userKey",
    GetUserRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.updateUser(userKey, request) -> User</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a specific user by their key
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.users().updateUser(
    "userKey",
    UserUpdateBody
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**timezoneId:** `Optional<String>` — IANA timezone identifier for the user, such as America/Los_Angeles.
    
</dd>
</dl>

<dl>
<dd>

**firstName:** `Optional<String>` — Given name for the user.
    
</dd>
</dl>

<dl>
<dd>

**lastName:** `Optional<String>` — Family name for the user.
    
</dd>
</dl>

<dl>
<dd>

**avatarIcon:** `Optional<ColoredIconBody>` — Avatar icon for agent users.
    
</dd>
</dl>

<dl>
<dd>

**automaticallySendInvoiceEmails:** `Optional<Boolean>` — Whether invoice emails should be sent automatically.
    
</dd>
</dl>

<dl>
<dd>

**emailsToSendInvoiceTo:** `Optional<List<String>>` — Who should receive invoices
    
</dd>
</dl>

<dl>
<dd>

**customerSpecifiedInvoiceData:** `Optional<String>` — Custom data that should be shown on the invoice
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.getUsersOnTeam(teamKey) -> UserListResponseWithPaging</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all the users on a single team including archived users, payer only users, agents, owners and regular members.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.users().getUsersOnTeam(
    "teamKey",
    GetUsersOnTeamRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.createAgentUser(teamKey, request) -> User</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates an agent on the team with the supplied playbook and returns its user record.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.users().createAgentUser(
    "teamKey",
    AgentUserCreateBody
        .builder()
        .name("name")
        .playbook("playbook")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `String` — Display name to assign to the new agent user.
    
</dd>
</dl>

<dl>
<dd>

**playbook:** `String` — Markdown playbook that controls the new agent user's behavior.
    
</dd>
</dl>

<dl>
<dd>

**assignmentMode:** `Optional<String>` — MANUAL: Streak never assigns the agent. AUTOMATIC: Streak assigns the agent to every new box created in a pipeline the agent has access to. Boxes created by CSV or bulk import are excluded. Defaults to MANUAL when omitted.
    
</dd>
</dl>

<dl>
<dd>

**status:** `Optional<String>` — Current status of the agent. Only ACTIVE agents run and may be auto-assigned to new boxes. Defaults to ACTIVE when omitted.
    
</dd>
</dl>

<dl>
<dd>

**avatarIcon:** `Optional<ColoredIconBody>` — Avatar icon for the new agent user.
    
</dd>
</dl>

<dl>
<dd>

**triggers:** `Optional<List<AgentTriggerBody>>` — What makes the agent run. When several triggers match one event, the agent runs once. Defaults to BOX_UPDATED and MENTIONED_IN_COMMENT when omitted, and must include both otherwise.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.getUserSettings() -> UserSettings</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the authenticated user's settings.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.users().getUserSettings();
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.updateUserSettings(request) -> UserSettings</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the supplied settings fields. Omitted fields remain unchanged. Specifying an individual field as null resets it to its default value.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.users().updateUserSettings(
    UserSettingsV2Body
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**streakIt:** `Optional<Boolean>` — Show the Add To Box button on Gmail thread rows.
    
</dd>
</dl>

<dl>
<dd>

**listIndicatorType:** `Optional<List<ListIndicator>>` — Information shown in the box indicator on Gmail thread rows.
    
</dd>
</dl>

<dl>
<dd>

**pixelTrackingDefaultOn:** `Optional<Boolean>` — Turn on email tracking by default for new emails.
    
</dd>
</dl>

<dl>
<dd>

**snippetAutoComplete:** `Optional<Boolean>` — Autocomplete snippets in compose.
    
</dd>
</dl>

<dl>
<dd>

**pipelineShared:** `Optional<List<NotificationChannel>>` — Notify when a pipeline is shared with the user.
    
</dd>
</dl>

<dl>
<dd>

**followedBox:** `Optional<Boolean>` — Notify about changes to boxes the user follows or is assigned to. When false, all followedBox* notifications are off.
    
</dd>
</dl>

<dl>
<dd>

**followedBoxStageChange:** `Optional<List<NotificationChannel>>` — Notify when a followed box changes stage. Ignored while followedBox is false.
    
</dd>
</dl>

<dl>
<dd>

**followedBoxNewComment:** `Optional<List<NotificationChannel>>` — Notify about new comments on followed boxes. Ignored while followedBox is false.
    
</dd>
</dl>

<dl>
<dd>

**followedAssignedToMe:** `Optional<List<NotificationChannel>>` — Notify when a box or task is assigned to the user. Ignored while followedBox is false.
    
</dd>
</dl>

<dl>
<dd>

**followedAssignedToSelf:** `Optional<List<NotificationChannel>>` — Notify when the user assigns a box or task to themselves. Ignored while followedBox is false.
    
</dd>
</dl>

<dl>
<dd>

**followedBoxDataChange:** `Optional<List<NotificationChannel>>` — Notify about data changes on followed boxes. Ignored while followedBox is false.
    
</dd>
</dl>

<dl>
<dd>

**anyBox:** `Optional<Boolean>` — Notify about changes to all other boxes the user can access. When false, all anyBox* notifications are off.
    
</dd>
</dl>

<dl>
<dd>

**anyBoxStageChange:** `Optional<List<NotificationChannel>>` — Notify when any box changes stage. Ignored while anyBox is false.
    
</dd>
</dl>

<dl>
<dd>

**anyBoxNewComment:** `Optional<List<NotificationChannel>>` — Notify about new comments on any box. Ignored while anyBox is false.
    
</dd>
</dl>

<dl>
<dd>

**anyBoxDataChange:** `Optional<List<NotificationChannel>>` — Notify about data changes on any box. Ignored while anyBox is false.
    
</dd>
</dl>

<dl>
<dd>

**newBox:** `Optional<List<NotificationChannel>>` — Notify when a new box is created.
    
</dd>
</dl>

<dl>
<dd>

**tasks:** `Optional<List<NotificationChannel>>` — Notify when tasks are due.
    
</dd>
</dl>

<dl>
<dd>

**tasksCompleted:** `Optional<List<NotificationChannel>>` — Notify when others complete tasks the user created.
    
</dd>
</dl>

<dl>
<dd>

**meetings:** `Optional<List<NotificationChannel>>` — Notify about new call logs and meeting notes.
    
</dd>
</dl>

<dl>
<dd>

**importJobStatus:** `Optional<List<NotificationChannel>>` — Notify when a pipeline import completes.
    
</dd>
</dl>

<dl>
<dd>

**firstTrackedThreadRead:** `Optional<List<NotificationChannel>>` — Notify the first time a tracked email is read.
    
</dd>
</dl>

<dl>
<dd>

**firstTrackedThreadClick:** `Optional<List<NotificationChannel>>` — Notify the first time a tracked email is clicked.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Agents
<details><summary><code>client.agents.getAgentSessions(agentUserKey) -> AgentSessionList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the agent's sessions a page at a time. Pass the returned nextCursor or previousCursor as cursor to get the next or previous page with the same direction and trigger kinds. A cursor can't be combined with start, direction, or triggerKinds.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.agents().getAgentSessions(
    "agentUserKey",
    GetAgentSessionsRequest
        .builder()
        .start(1646870400000L)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agentUserKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**direction:** `Optional<GetAgentSessionsRequestDirection>` — older lists newest first. newer lists oldest first.
    
</dd>
</dl>

<dl>
<dd>

**start:** `Optional<Long>` — Where the first page starts, in epoch milliseconds: sessions that started before it when paging older, at or after it when paging newer. Without it, paging older starts at the newest session and paging newer at the oldest.
    
</dd>
</dl>

<dl>
<dd>

**triggerKinds:** `Optional<String>` — Lists sessions with at least one invocation matching any of the supplied trigger kinds. Pass a comma-separated list such as SCHEDULE,WEBHOOK or a JSON array such as ["SCHEDULE","WEBHOOK"].
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — Cursor returned by the previous response. Omit or leave empty to start from the beginning.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` — Maximum number of results to return. Defaults to 100. Values above 500 are capped.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.getSession(sessionId) -> AgentSessionDetail</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the session summary, changes, invocation inputs and transcript. Requires read access to the agent and every box referenced by its invocations.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.agents().getSession(
    "sessionId",
    GetSessionRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sessionId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.getTeamAgentStats(teamKey) -> AgentStatsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns each agent's assigned box count, session counts for the past seven days and latest session start across all time.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.agents().getTeamAgentStats(
    "teamKey",
    GetTeamAgentStatsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Comments
<details><summary><code>client.comments.getComments(boxKey) -> CommentListResponseWithPaging</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists comments on a box
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.comments().getComments(
    "boxKey",
    GetCommentsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**boxKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.comments.createComment(boxKey, request) -> Comment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a comment on a box
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.comments().createComment(
    "boxKey",
    CommentCreateBody
        .builder()
        .message("message")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**boxKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**message:** `String` — Comment text.
    
</dd>
</dl>

<dl>
<dd>

**mentions:** `Optional<List<CommentMentionBody>>` — Mention ranges in the comment text.
    
</dd>
</dl>

<dl>
<dd>

**parent:** `Optional<String>` — Parent comment key when creating a reply.
    
</dd>
</dl>

<dl>
<dd>

**searchForAtMentions:** `Optional<Boolean>` — Whether to scan the comment text for unstructured @mentions of users display name, first name or email address.
    
</dd>
</dl>

<dl>
<dd>

**disableNotifications:** `Optional<Boolean>` — When true, disables notifications to following and assigned users of the box, only users explicitly @mentioned in this comment are notified.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.comments.getComment(commentKey) -> Comment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a comment by key
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.comments().getComment(
    "commentKey",
    GetCommentRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**commentKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.comments.updateComment(commentKey, request) -> Comment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a comment by key
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.comments().updateComment(
    "commentKey",
    CommentUpdateBody
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**commentKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**message:** `Optional<String>` — New comment text. Omit this field to keep the existing comment text unchanged.
    
</dd>
</dl>

<dl>
<dd>

**mentions:** `Optional<List<CommentMentionBody>>` — New mention ranges for the comment text. Omit this field to keep existing mentions unchanged.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.comments.deleteComment(commentKey) -> OperationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a comment by key
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.comments().deleteComment(
    "commentKey",
    DeleteCommentRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**commentKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.comments.reactToComment(commentKey, request) -> Comment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Adds an emoji reaction to a comment
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.comments().reactToComment(
    "commentKey",
    ReactToCommentRequest
        .builder()
        .body(
            CommentReactionBody
                .builder()
                .emoji("emoji")
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**commentKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `CommentReactionBody` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.comments.unreactToComment(commentKey, request) -> Comment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Removes an emoji reaction from a comment
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.comments().unreactToComment(
    "commentKey",
    UnreactToCommentRequest
        .builder()
        .body(
            CommentReactionBody
                .builder()
                .emoji("emoji")
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**commentKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `CommentReactionBody` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Meetings
<details><summary><code>client.meetings.getMeetings(boxKey) -> MeetingListResponseWithPaging</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists meetings and call logs on a box
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.meetings().getMeetings(
    "boxKey",
    GetMeetingsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**boxKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` — Number of items to return.
    
</dd>
</dl>

<dl>
<dd>

**page:** `Optional<Integer>` — Zero-based page number
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.meetings.createMeeting(boxKey, request) -> Meeting</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a meeting or call log on a box
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.meetings().createMeeting(
    "boxKey",
    MeetingCreateBody
        .builder()
        .meetingType(MeetingType.CALL_LOG)
        .startTimestamp(1646870400000L)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**boxKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**meetingType:** `MeetingType` — Meeting type.
    
</dd>
</dl>

<dl>
<dd>

**startTimestamp:** `Long` — Meeting start timestamp, in epoch milliseconds.
    
</dd>
</dl>

<dl>
<dd>

**duration:** `Optional<Long>` — Meeting duration in milliseconds.
    
</dd>
</dl>

<dl>
<dd>

**notes:** `Optional<String>` — Meeting notes.
    
</dd>
</dl>

<dl>
<dd>

**taskKeys:** `Optional<List<String>>` — Task keys associated with this meeting.
    
</dd>
</dl>

<dl>
<dd>

**isDraft:** `Optional<Boolean>` — Whether this meeting is a draft.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.meetings.getMeeting(meetingKey) -> Meeting</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a meeting or call log by key
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.meetings().getMeeting(
    "meetingKey",
    GetMeetingRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**meetingKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.meetings.updateMeeting(meetingKey, request) -> Meeting</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a meeting or call log by key
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.meetings().updateMeeting(
    "meetingKey",
    MeetingUpdateBody
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**meetingKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**meetingType:** `Optional<String>` — New meeting type. Omit this field to keep the existing meeting type unchanged.
    
</dd>
</dl>

<dl>
<dd>

**startTimestamp:** `Optional<Long>` — New meeting start timestamp, in epoch milliseconds. Omit this field to keep the existing start time unchanged.
    
</dd>
</dl>

<dl>
<dd>

**duration:** `Optional<Long>` — New meeting duration in milliseconds. Omit this field to keep the existing duration unchanged.
    
</dd>
</dl>

<dl>
<dd>

**notes:** `Optional<String>` — New meeting notes. Omit this field to keep the existing notes unchanged.
    
</dd>
</dl>

<dl>
<dd>

**isDraft:** `Optional<Boolean>` — Whether to publish a draft meeting. Omit this field to keep the existing draft state unchanged.
    
</dd>
</dl>

<dl>
<dd>

**taskKeys:** `Optional<List<String>>` — Replacement task keys associated with this meeting. Omit this field to keep existing task keys unchanged.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.meetings.deleteMeeting(meetingKey) -> OperationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a meeting or call log by key
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.meetings().deleteMeeting(
    "meetingKey",
    DeleteMeetingRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**meetingKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Tasks
<details><summary><code>client.tasks.getTasksForBox(boxKey) -> TaskListResponseWithPaging</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists tasks on a box, ordered by creation date.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.tasks().getTasksForBox(
    "boxKey",
    GetTasksForBoxRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**boxKey:** `String` — Key for the box whose tasks should be listed.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` — Number of items to return. Maximum: 1000
    
</dd>
</dl>

<dl>
<dd>

**page:** `Optional<Integer>` — Zero-based page number
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tasks.createTask(boxKey, request) -> Task</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a task on a box.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.tasks().createTask(
    "boxKey",
    TaskCreateBody
        .builder()
        .text("text")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**boxKey:** `String` — Key for the box to create the task on.
    
</dd>
</dl>

<dl>
<dd>

**text:** `String` — Task text.
    
</dd>
</dl>

<dl>
<dd>

**dueDate:** `Optional<Long>` — Task due date, in epoch milliseconds. Use -1 to create a task with no due date.
    
</dd>
</dl>

<dl>
<dd>

**assignedTo:** `Optional<List<AssigneeInput>>` — Users to assign to this task, each identified by userKey or email. Omit to assign the creator. Send [] to create an unassigned task.
    
</dd>
</dl>

<dl>
<dd>

**meetingKey:** `Optional<String>` — Key for the meeting this task belongs to, when any.
    
</dd>
</dl>

<dl>
<dd>

**isDraft:** `Optional<Boolean>` — Whether to create this task as a draft. Draft tasks do not send notifications or webhooks.
    
</dd>
</dl>

<dl>
<dd>

**teamContactKey:** `Optional<String>` — Key for the contact used to infer suggested task actions.
    
</dd>
</dl>

<dl>
<dd>

**draft:** `Optional<Boolean>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tasks.getAssignedTasks() -> TaskListResponseWithPaging</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists tasks across all pipelines and boxes. By default, returns incomplete tasks assigned to the current user before tomorrow in the user's timezone, which includes today's and overdue tasks. Use userKeys, pipelineKey, includeCompleted, direction, limit, and sortOrder to page through other agenda slices.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.tasks().getAssignedTasks(
    GetAssignedTasksRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**direction:** `Optional<String>` — Agenda direction. Accepted values are desc, past, asc, and future. Defaults to desc.
    
</dd>
</dl>

<dl>
<dd>

**includeCompleted:** `Optional<Boolean>` — Whether completed tasks should be included in the returned agenda.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` — Maximum number of tasks to return per assigned user.
    
</dd>
</dl>

<dl>
<dd>

**pipelineKey:** `Optional<String>` — Key for the pipeline to filter tasks to. Omit to search across all visible pipelines.
    
</dd>
</dl>

<dl>
<dd>

**sortOrder:** `Optional<String>` — Opaque 30-digit sort cursor returned as task.sortOrder. Omit to use tomorrow at local midnight as the cursor boundary.
    
</dd>
</dl>

<dl>
<dd>

**userKeys:** `Optional<List<String>>` — User keys whose assigned tasks should be returned. Omit to return tasks assigned to the current user.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tasks.getTask(taskKey) -> Task</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single task by key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.tasks().getTask(
    "taskKey",
    GetTaskRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**taskKey:** `String` — Key for the task to return.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tasks.updateTask(taskKey, request) -> Task</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a task by key. Omitted body fields are left unchanged.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.tasks().updateTask(
    "taskKey",
    TaskUpdateBody
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**taskKey:** `String` — Key for the task to update.
    
</dd>
</dl>

<dl>
<dd>

**text:** `Optional<String>` — New task text. Omit this field to keep existing text unchanged.
    
</dd>
</dl>

<dl>
<dd>

**dueDate:** `Optional<Long>` — New task due date, in epoch milliseconds. Use -1 to clear the due date.
    
</dd>
</dl>

<dl>
<dd>

**status:** `Optional<String>` — New task completion status. Omit this field to keep existing status unchanged.
    
</dd>
</dl>

<dl>
<dd>

**assignedTo:** `Optional<List<AssigneeInput>>` — Replaces all task assignees. Identify each user by userKey or email. Send [] to remove all assignees. Omit to keep current assignees.
    
</dd>
</dl>

<dl>
<dd>

**meetingKey:** `Optional<String>` — Key for the meeting this task belongs to. Omit this field to keep existing meeting unchanged.
    
</dd>
</dl>

<dl>
<dd>

**isDraft:** `Optional<Boolean>` — Whether to publish a draft task. Omit this field to keep existing draft state unchanged.
    
</dd>
</dl>

<dl>
<dd>

**draft:** `Optional<Boolean>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tasks.deleteTask(taskKey) -> OperationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a task by key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.tasks().deleteTask(
    "taskKey",
    DeleteTaskRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**taskKey:** `String` — Key for the task to delete.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Contacts
<details><summary><code>client.contacts.getContacts(request) -> Map&amp;lt;String, Contact&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns accessible contacts indexed by their requested keys. Missing and inaccessible contacts are omitted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.contacts().getContacts(
    Arrays.asList("string")
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `List<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.getContact(contactKey) -> Contact</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns an accessible contact by key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.contacts().getContact(
    "contactKey",
    GetContactRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**contactKey:** `String` — Key of the contact.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.updateContact(contactKey, request) -> Contact</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Applies supplied changes. Null or omitted fields remain unchanged.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.contacts().updateContact(
    "contactKey",
    ContactUpdate
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**contactKey:** `String` — Key of the contact.
    
</dd>
</dl>

<dl>
<dd>

**givenName:** `Optional<String>` — New given name; an empty string clears it if another identifier remains.
    
</dd>
</dl>

<dl>
<dd>

**familyName:** `Optional<String>` — New family name; an empty string clears it if another identifier remains.
    
</dd>
</dl>

<dl>
<dd>

**title:** `Optional<String>` — New job title; an empty string clears it.
    
</dd>
</dl>

<dl>
<dd>

**other:** `Optional<String>` — New notes; an empty string clears them.
    
</dd>
</dl>

<dl>
<dd>

**emailAddresses:** `Optional<List<String>>` — Replacement email addresses; a contact must retain an email address or a name.
    
</dd>
</dl>

<dl>
<dd>

**phoneNumbers:** `Optional<List<String>>` — Replacement phone numbers. Empty entries are removed.
    
</dd>
</dl>

<dl>
<dd>

**addresses:** `Optional<List<String>>` — Replacement postal addresses. Empty entries are removed.
    
</dd>
</dl>

<dl>
<dd>

**domains:** `Optional<List<String>>` — Replacement website domains.
    
</dd>
</dl>

<dl>
<dd>

**twitterHandle:** `Optional<String>` — Replacement Twitter handle.
    
</dd>
</dl>

<dl>
<dd>

**facebookHandle:** `Optional<String>` — Replacement Facebook handle.
    
</dd>
</dl>

<dl>
<dd>

**linkedinHandle:** `Optional<String>` — Replacement LinkedIn handle.
    
</dd>
</dl>

<dl>
<dd>

**instagramHandle:** `Optional<String>` — Replacement Instagram handle.
    
</dd>
</dl>

<dl>
<dd>

**photoUrl:** `Optional<String>` — Replacement photo URL.
    
</dd>
</dl>

<dl>
<dd>

**fields:** `Optional<Map<String, Optional<String>>>` — Custom-field values to merge by field key. Null entries are ignored; an empty map leaves existing fields unchanged.
    
</dd>
</dl>

<dl>
<dd>

**contactLinks:** `Optional<List<ContactLinkInput>>` — Replacement links to contacts; an empty list removes the links.
    
</dd>
</dl>

<dl>
<dd>

**orgLinks:** `Optional<List<OrganizationLinkInput>>` — Replacement links to organizations; an empty list removes the links.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.deleteContact(contactKey) -> OperationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a contact and schedules cleanup of its links. A missing contact returns 404.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.contacts().deleteContact(
    "contactKey",
    DeleteContactRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**contactKey:** `String` — Key of the contact.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.listContacts(teamKey) -> ContactPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists contacts in stable order. Pass the returned cursor to continue; keep the same after filter across pages. A full last page may be followed by an empty page.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.contacts().listContacts(
    "teamKey",
    ListContactsRequest
        .builder()
        .after(1646870400L)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` — Key of the team.
    
</dd>
</dl>

<dl>
<dd>

**after:** `Optional<Long>` — Include contacts last saved at or after this epoch-seconds timestamp.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — Cursor returned by the previous response. Omit or leave empty to start from the beginning.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` — Maximum number of results to return. Defaults to 100. Values above 1000 are capped.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.createContact(teamKey, request) -> Contact</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a contact from its basic details. Links and custom fields require a subsequent update.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.contacts().createContact(
    "teamKey",
    ContactCreate
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` — Key of the team.
    
</dd>
</dl>

<dl>
<dd>

**getIfExisting:** `Optional<Boolean>` — Return an existing email match instead of creating a contact. When getIfExisting=true, an email match is returned without merging new values.
    
</dd>
</dl>

<dl>
<dd>

**givenName:** `Optional<String>` — Given name.
    
</dd>
</dl>

<dl>
<dd>

**familyName:** `Optional<String>` — Family name.
    
</dd>
</dl>

<dl>
<dd>

**title:** `Optional<String>` — Job title.
    
</dd>
</dl>

<dl>
<dd>

**other:** `Optional<String>` — Additional notes about the contact.
    
</dd>
</dl>

<dl>
<dd>

**emailAddresses:** `Optional<List<String>>` — Email addresses for the contact.
    
</dd>
</dl>

<dl>
<dd>

**phoneNumbers:** `Optional<List<String>>` — Phone numbers for the contact.
    
</dd>
</dl>

<dl>
<dd>

**addresses:** `Optional<List<String>>` — Postal addresses for the contact.
    
</dd>
</dl>

<dl>
<dd>

**domains:** `Optional<List<String>>` — Website domains associated with the contact.
    
</dd>
</dl>

<dl>
<dd>

**twitterHandle:** `Optional<String>` — Twitter handle.
    
</dd>
</dl>

<dl>
<dd>

**facebookHandle:** `Optional<String>` — Facebook handle.
    
</dd>
</dl>

<dl>
<dd>

**linkedinHandle:** `Optional<String>` — LinkedIn handle.
    
</dd>
</dl>

<dl>
<dd>

**instagramHandle:** `Optional<String>` — Instagram handle.
    
</dd>
</dl>

<dl>
<dd>

**photoUrl:** `Optional<String>` — URL for the contact's photo.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.listContactFields(teamKey) -> Map&amp;lt;String, TeamField&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the team's custom contact field definitions, indexed by field key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.contacts().listContactFields(
    "teamKey",
    ListContactFieldsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.createContactField(teamKey, request) -> TeamField</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a custom contact field for a team and assigns its field key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.contacts().createContactField(
    "teamKey",
    CreateContactFieldRequest
        .builder()
        .body(
            DirectoryFieldBody
                .builder()
                .name("name")
                .type(FieldType.TEXT_INPUT)
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `DirectoryFieldBody` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.getContactField(teamKey, fieldKey) -> TeamField</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one custom contact field definition for a team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.contacts().getContactField(
    "teamKey",
    "fieldKey",
    GetContactFieldRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**fieldKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.updateContactField(teamKey, fieldKey, request) -> TeamField</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces a custom contact field definition. Omitted optional properties are cleared.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.contacts().updateContactField(
    "teamKey",
    "fieldKey",
    UpdateContactFieldRequest
        .builder()
        .body(
            DirectoryFieldBody
                .builder()
                .name("name")
                .type(FieldType.TEXT_INPUT)
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**fieldKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `DirectoryFieldBody` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.deleteContactField(teamKey, fieldKey) -> OperationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a custom contact field definition and schedules its stored values for removal.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.contacts().deleteContactField(
    "teamKey",
    "fieldKey",
    DeleteContactFieldRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**fieldKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.contacts.updateContactFieldValue(teamKey, contactKey, fieldKey, request) -> OperationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sets one custom text field value on a contact. An empty string clears its text.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.contacts().updateContactFieldValue(
    "teamKey",
    "contactKey",
    "fieldKey",
    UpdateContactFieldValueRequest
        .builder()
        .body(
            DirectoryFieldValueUpdateBody
                .builder()
                .value("value")
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**contactKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**fieldKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `DirectoryFieldValueUpdateBody` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organizations
<details><summary><code>client.organizations.getOrganizations(request) -> Map&amp;lt;String, Organization&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns organizations keyed by their organization keys. Missing and inaccessible organizations are omitted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().getOrganizations(
    Arrays.asList("string")
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `List<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.getOrganization(organizationKey) -> Organization</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns an organization accessible to the current user, including custom fields and relationships.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().getOrganization(
    "organizationKey",
    GetOrganizationRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationKey:** `String` — Key of the organization.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.updateOrganization(organizationKey, request) -> Organization</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an organization. Omitted and null properties are unchanged. Supplied lists replace existing lists, subject to field validation.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().updateOrganization(
    "organizationKey",
    OrganizationUpdateBody
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationKey:** `String` — Key of the organization.
    
</dd>
</dl>

<dl>
<dd>

**name:** `Optional<String>` — Replacement organization name. A name or domain must remain after the update.
    
</dd>
</dl>

<dl>
<dd>

**other:** `Optional<String>` — Replacement notes. An empty string clears the notes.
    
</dd>
</dl>

<dl>
<dd>

**domains:** `Optional<List<String>>` — Replacement domains, with the primary domain first. An empty list clears domains if a name remains.
    
</dd>
</dl>

<dl>
<dd>

**industry:** `Optional<String>` — Replacement industry.
    
</dd>
</dl>

<dl>
<dd>

**phoneNumbers:** `Optional<List<String>>` — Replacement phone numbers. An empty list clears existing phone numbers.
    
</dd>
</dl>

<dl>
<dd>

**addresses:** `Optional<List<String>>` — Replacement postal addresses. An empty list clears existing addresses.
    
</dd>
</dl>

<dl>
<dd>

**employeeCount:** `Optional<String>` — Replacement company size as text, including employee-count ranges.
    
</dd>
</dl>

<dl>
<dd>

**logoUrl:** `Optional<String>` — Replacement organization logo URL.
    
</dd>
</dl>

<dl>
<dd>

**twitterHandle:** `Optional<String>` — Replacement Twitter profile handle or URL.
    
</dd>
</dl>

<dl>
<dd>

**facebookHandle:** `Optional<String>` — Replacement Facebook profile handle or URL.
    
</dd>
</dl>

<dl>
<dd>

**linkedinHandle:** `Optional<String>` — Replacement LinkedIn profile handle or URL.
    
</dd>
</dl>

<dl>
<dd>

**instagramHandle:** `Optional<String>` — Replacement Instagram profile handle or URL.
    
</dd>
</dl>

<dl>
<dd>

**contactLinks:** `Optional<List<ContactLinkInput>>` — Replacement contact relationships. An empty list removes existing relationships.
    
</dd>
</dl>

<dl>
<dd>

**orgLinks:** `Optional<List<OrganizationLinkInput>>` — Replacement organization relationships. An empty list removes existing relationships.
    
</dd>
</dl>

<dl>
<dd>

**fields:** `Optional<Map<String, Optional<String>>>` — Custom field values to change, keyed by field ID. Omitted keys and null values are unchanged; an empty object makes no changes.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.deleteOrganization(organizationKey) -> OperationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes an organization and schedules removal of its relationships and box links.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().deleteOrganization(
    "organizationKey",
    DeleteOrganizationRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationKey:** `String` — Key of the organization.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.listOrganizations(teamKey) -> OrganizationPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns organizations in a team, ordered by key. Pass the returned cursor to retrieve the next page.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().listOrganizations(
    "teamKey",
    ListOrganizationsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` — Key of the team.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — Cursor returned by the previous response. Omit or leave empty to start from the beginning.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` — Maximum number of results to return. Defaults to 100. Values above 1000 are capped.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.createOrganization(teamKey, request) -> Organization</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates an organization in a team. Available enrichment data may fill missing details. Provide a name or at least one domain. Set custom fields and relationships in a subsequent update.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().createOrganization(
    "teamKey",
    OrganizationCreateBody
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` — Key of the team.
    
</dd>
</dl>

<dl>
<dd>

**getIfExisting:** `Optional<Boolean>` — Return an existing organization matching a supplied domain instead of creating another organization. The supplied values are not merged into the existing organization.
    
</dd>
</dl>

<dl>
<dd>

**name:** `Optional<String>` — Organization name.
    
</dd>
</dl>

<dl>
<dd>

**other:** `Optional<String>` — Freeform notes about the organization.
    
</dd>
</dl>

<dl>
<dd>

**domains:** `Optional<List<String>>` — Website domains for the organization, with the primary domain first.
    
</dd>
</dl>

<dl>
<dd>

**industry:** `Optional<String>` — Industry of the organization.
    
</dd>
</dl>

<dl>
<dd>

**phoneNumbers:** `Optional<List<String>>` — Phone numbers for the organization.
    
</dd>
</dl>

<dl>
<dd>

**addresses:** `Optional<List<String>>` — Postal addresses for the organization.
    
</dd>
</dl>

<dl>
<dd>

**employeeCount:** `Optional<String>` — Company size as text, which can include an employee-count range.
    
</dd>
</dl>

<dl>
<dd>

**logoUrl:** `Optional<String>` — URL of the organization's logo.
    
</dd>
</dl>

<dl>
<dd>

**twitterHandle:** `Optional<String>` — Twitter profile handle or URL.
    
</dd>
</dl>

<dl>
<dd>

**facebookHandle:** `Optional<String>` — Facebook profile handle or URL.
    
</dd>
</dl>

<dl>
<dd>

**linkedinHandle:** `Optional<String>` — LinkedIn profile handle or URL.
    
</dd>
</dl>

<dl>
<dd>

**instagramHandle:** `Optional<String>` — Instagram profile handle or URL.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.listOrganizationFields(teamKey) -> Map&amp;lt;String, TeamField&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the team's custom organization field definitions, indexed by field key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().listOrganizationFields(
    "teamKey",
    ListOrganizationFieldsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.createOrganizationField(teamKey, request) -> TeamField</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a custom organization field for a team and assigns its field key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().createOrganizationField(
    "teamKey",
    CreateOrganizationFieldRequest
        .builder()
        .body(
            DirectoryFieldBody
                .builder()
                .name("name")
                .type(FieldType.TEXT_INPUT)
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `DirectoryFieldBody` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.getOrganizationField(teamKey, fieldKey) -> TeamField</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one custom organization field definition for a team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().getOrganizationField(
    "teamKey",
    "fieldKey",
    GetOrganizationFieldRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**fieldKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.updateOrganizationField(teamKey, fieldKey, request) -> TeamField</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces a custom organization field definition. Omitted optional properties are cleared.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().updateOrganizationField(
    "teamKey",
    "fieldKey",
    UpdateOrganizationFieldRequest
        .builder()
        .body(
            DirectoryFieldBody
                .builder()
                .name("name")
                .type(FieldType.TEXT_INPUT)
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**fieldKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `DirectoryFieldBody` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.deleteOrganizationField(teamKey, fieldKey) -> OperationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a custom organization field definition and schedules its stored values for removal.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().deleteOrganizationField(
    "teamKey",
    "fieldKey",
    DeleteOrganizationFieldRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**fieldKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.updateOrganizationFieldValue(teamKey, organizationKey, fieldKey, request) -> OperationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sets one custom text field value on an organization. An empty string clears its text.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().updateOrganizationFieldValue(
    "teamKey",
    "organizationKey",
    "fieldKey",
    UpdateOrganizationFieldValueRequest
        .builder()
        .body(
            DirectoryFieldValueUpdateBody
                .builder()
                .value("value")
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**organizationKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**fieldKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `DirectoryFieldValueUpdateBody` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Pipelines
<details><summary><code>client.pipelines.listPipelines() -> PipelineListResponseWithPaging</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists pipelines accessible to the current user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.pipelines().listPipelines(
    ListPipelinesRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sortBy:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` — Number of items to return.
    
</dd>
</dl>

<dl>
<dd>

**page:** `Optional<Integer>` — Zero-based page number
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.pipelines.createPipeline(request) -> Pipeline</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a basic pipeline.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.pipelines().createPipeline(
    PipelineCreate
        .builder()
        .name("name")
        .teamKey("teamKey")
        .stages(
            Arrays.asList("stages")
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `String` — Pipeline name.
    
</dd>
</dl>

<dl>
<dd>

**teamKey:** `String` — Key for the team that will own the pipeline.
    
</dd>
</dl>

<dl>
<dd>

**stages:** `List<String>` — Stage names in display order.
    
</dd>
</dl>

<dl>
<dd>

**icon:** `Optional<String>` — Pipeline icon name.
    
</dd>
</dl>

<dl>
<dd>

**description:** `Optional<String>` — Pipeline description.
    
</dd>
</dl>

<dl>
<dd>

**templateType:** `Optional<String>` — Template identifier associated with the pipeline.
    
</dd>
</dl>

<dl>
<dd>

**fields:** `Optional<List<PipelineFieldCreate>>` — Fields to create in the pipeline.
    
</dd>
</dl>

<dl>
<dd>

**defaultPermissionSetName:** `Optional<String>` — Default permission set for users without an explicit assignment.
    
</dd>
</dl>

<dl>
<dd>

**sharingRestrictedToTeam:** `Optional<Boolean>` — Whether sharing is restricted to members of the owning team.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.pipelines.getPipeline(pipelineKey) -> Pipeline</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a pipeline by key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.pipelines().getPipeline(
    "pipelineKey",
    GetPipelineRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.pipelines.updatePipeline(pipelineKey, request) -> Pipeline</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the supplied Pipeline fields. Omitted fields remain unchanged.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.pipelines().updatePipeline(
    "pipelineKey",
    PipelineUpdate
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**teamKey:** `Optional<String>` — New team key. Omit to keep the current team.
    
</dd>
</dl>

<dl>
<dd>

**icon:** `Optional<String>` — New icon. Omit to keep the current icon.
    
</dd>
</dl>

<dl>
<dd>

**name:** `Optional<String>` — New name. Omit to keep the current name.
    
</dd>
</dl>

<dl>
<dd>

**description:** `Optional<String>` — New description. Omit to keep the current description.
    
</dd>
</dl>

<dl>
<dd>

**sharingRestrictedToTeam:** `Optional<Boolean>` — New team sharing restriction. Omit to keep the current value.
    
</dd>
</dl>

<dl>
<dd>

**stageOrder:** `Optional<List<String>>` — Complete stage order. Omit to keep the current order; an empty list is invalid.
    
</dd>
</dl>

<dl>
<dd>

**stageColorTheme:** `Optional<String>` — New stage color theme. Omit to keep the current theme.
    
</dd>
</dl>

<dl>
<dd>

**customPermissionSets:** `Optional<Map<String, Optional<PipelinePermissionSetInput>>>` — Replacement custom permission sets. Omit to keep existing sets.
    
</dd>
</dl>

<dl>
<dd>

**defaultPermissionSetName:** `Optional<String>` — New default permission set. Omit to keep the current value.
    
</dd>
</dl>

<dl>
<dd>

**aclEntries:** `Optional<List<PipelineSharingEntryInput>>` — Replacement sharing entries. Omit to keep existing sharing; an empty list is invalid.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.pipelines.deletePipeline(pipelineKey) -> OperationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes an empty pipeline.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.pipelines().deletePipeline(
    "pipelineKey",
    DeletePipelineRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Snippets
<details><summary><code>client.snippets.listPipelineSnippets(pipelineKey) -> SnippetListResponseWithPaging</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the reusable email templates shared with one pipeline, newest first. Use this to find a team's standard replies, such as a sales follow-up or a candidate invitation. Personal snippets and templates from other pipelines are excluded. Results include the original email body. Use limit to keep responses small. Start at page 0 and increment page with the same limit while hasNextPage is true. Omitting limit returns every match.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.snippets().listPipelineSnippets(
    "pipelineKey",
    ListPipelineSnippetsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` — Key of the pipeline whose shared templates to list.
    
</dd>
</dl>

<dl>
<dd>

**includeTemplate:** `Optional<Boolean>` — Include the template for each snippet by default. Set to false for a smaller response that still includes the original subject and snippetText.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` — Number of items to return.
    
</dd>
</dl>

<dl>
<dd>

**page:** `Optional<Integer>` — Zero-based page number
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.snippets.listSnippets() -> SnippetListResponseWithPaging</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Finds reusable Gmail templates in the user's personal snippets and pipelines they can access. Search by name, shortcut or a phrase from the email. Name and shortcut matches come first, then subject matches, then body matches. Use the returned key to read, edit or delete a snippet. Use limit to keep responses small. Start at page 0 and increment page with the same limit while hasNextPage is true. Omitting limit returns every match.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.snippets().listSnippets(
    ListSnippetsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**includeTemplate:** `Optional<Boolean>` — Include the template for each snippet by default. Set to false for a smaller response that still includes the original subject and snippetText.
    
</dd>
</dl>

<dl>
<dd>

**query:** `Optional<String>` — Case-insensitive text to find in names, shortcuts, subjects or visible email text. Omit to list snippets newest first.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` — Number of items to return.
    
</dd>
</dl>

<dl>
<dd>

**page:** `Optional<Integer>` — Zero-based page number
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.snippets.createSnippet(request) -> Snippet</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Saves a reusable email template for Gmail, such as a follow-up or introduction. Give it a name so the user can find it, and optionally a shortcut to insert it while composing. The subject and body can contain variables for personalization. Omit pipelineKey for a personal snippet or supply it to share with that pipeline. Each call creates a separate template and sends no email.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.snippets().createSnippet(
    SnippetCreateBody
        .builder()
        .snippetName("snippetName")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**snippetName:** `String` — Snippet name; must be nonblank and at most 499 characters.
    
</dd>
</dl>

<dl>
<dd>

**snippetText:** `Optional<String>` — Template body. Use {{contact_givenName|there}} to greet a recipient by first name, falling back to 'there'.
    
</dd>
</dl>

<dl>
<dd>

**snippetType:** `Optional<String>` — Use TEXT for plain text or HTML for markup. Defaults to HTML.
    
</dd>
</dl>

<dl>
<dd>

**subject:** `Optional<String>` — Optional email subject.
    
</dd>
</dl>

<dl>
<dd>

**snippetKeyShortcut:** `Optional<String>` — Shortcut to type in Gmail to insert this template. Cannot start with + or @.
    
</dd>
</dl>

<dl>
<dd>

**pipelineKey:** `Optional<String>` — Pipeline to share the snippet with; omit to create a personal snippet.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.snippets.getSnippet(snippetKey) -> Snippet</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reads a saved Gmail template. Use template.bodyText to read the message, template.bodyHtml for a formatted draft and snippetText to edit the saved body in its original format. Check template.variables for placeholders to fill when drafting. For example, in 'Hi {{contact_givenName|there}}', use the contact's first name if known or 'there' otherwise. Reading a snippet leaves the placeholders intact and sends no email.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.snippets().getSnippet(
    "snippetKey",
    GetSnippetRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**snippetKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.snippets.updateSnippet(snippetKey, request) -> Snippet</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Edits a saved Gmail template for future use. Changes to a shared snippet affect everyone using it in the pipeline. Omitted or null fields keep their values. To edit the body, read the snippet first and replace snippetText in its existing format. To share it, set partOfPipeline to true and supply pipelineKey. To make it personal, set partOfPipeline to false and omit pipelineKey. Changing sharing can change the snippet key. Use the key in the response for subsequent calls.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.snippets().updateSnippet(
    "snippetKey",
    SnippetUpdateBody
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**snippetKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**snippetName:** `Optional<String>` — New name; must be nonblank and at most 499 characters.
    
</dd>
</dl>

<dl>
<dd>

**snippetText:** `Optional<String>` — Entire replacement body in the existing snippetType format. An empty string clears it.
    
</dd>
</dl>

<dl>
<dd>

**subject:** `Optional<String>` — New email subject; an empty string clears the subject.
    
</dd>
</dl>

<dl>
<dd>

**snippetKeyShortcut:** `Optional<String>` — New Gmail shortcut. Cannot start with + or @. An empty string removes it.
    
</dd>
</dl>

<dl>
<dd>

**pipelineKey:** `Optional<String>` — Destination pipeline. Sharing a personal snippet also requires partOfPipeline to be true.
    
</dd>
</dl>

<dl>
<dd>

**partOfPipeline:** `Optional<Boolean>` — False makes a shared snippet personal and requires pipelineKey to be omitted or null. True requires pipelineKey.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.snippets.deleteSnippet(snippetKey) -> OperationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a saved email template the user can edit. Deleting a shared snippet removes it for everyone who uses it in that pipeline. To keep the template for personal use, change its sharing instead. Deleting a snippet leaves previously sent emails intact.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.snippets().deleteSnippet(
    "snippetKey",
    DeleteSnippetRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**snippetKey:** `String` — Key of the saved template to delete.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Webhooks
<details><summary><code>client.webhooks.getWebHooksForPipeline(pipelineKey) -> WebHookListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists accessible subscriptions, newest first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.webhooks().getWebHooksForPipeline(
    "pipelineKey",
    GetWebHooksForPipelineRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` — Number of items to return.
    
</dd>
</dl>

<dl>
<dd>

**page:** `Optional<Integer>` — Zero-based page number
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.createWebHookForPipeline(pipelineKey, request) -> WebHook</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Subscribes to a pipeline event. A body scope that conflicts with the URL returns 400.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.webhooks().createWebHookForPipeline(
    "pipelineKey",
    CreateWebHookForPipelineRequest
        .builder()
        .body(
            WebHookCreateBody
                .builder()
                .event(WebHookEvent.BOX_CREATE)
                .targetUrl("targetUrl")
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `WebHookCreateBody` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.getWebHooksForTeam(teamKey) -> WebHookListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists accessible subscriptions, newest first. Omit limit to return all results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.webhooks().getWebHooksForTeam(
    "teamKey",
    GetWebHooksForTeamRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` — Number of items to return.
    
</dd>
</dl>

<dl>
<dd>

**page:** `Optional<Integer>` — Zero-based page number
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.createWebHookForTeam(teamKey, request) -> WebHook</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Subscribes to a contact or organization event. A body scope that conflicts with the URL returns 400.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.webhooks().createWebHookForTeam(
    "teamKey",
    CreateWebHookForTeamRequest
        .builder()
        .body(
            WebHookCreateBody
                .builder()
                .event(WebHookEvent.BOX_CREATE)
                .targetUrl("targetUrl")
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `WebHookCreateBody` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.createWebHook(request) -> WebHook</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Subscribes to an event for one pipeline or team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.webhooks().createWebHook(
    WebHookCreateBody
        .builder()
        .event(WebHookEvent.BOX_CREATE)
        .targetUrl("targetUrl")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `WebHookCreateBody` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.getWebHook(webHookKey) -> WebHook</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a subscription created by the authenticated user, subject to its team or pipeline permissions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.webhooks().getWebHook(
    "webHookKey",
    GetWebHookRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**webHookKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.updateWebHook(webHookKey, request) -> WebHook</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the destination, token or event. Omitted and null fields remain unchanged; the scope cannot change.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.webhooks().updateWebHook(
    "webHookKey",
    WebHookUpdateBody
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**webHookKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**event:** `Optional<String>` — New event; must remain in the same pipeline or team event family.
    
</dd>
</dl>

<dl>
<dd>

**targetUrl:** `Optional<String>` — New nonempty URL for webhook deliveries.
    
</dd>
</dl>

<dl>
<dd>

**token:** `Optional<String>` — New delivery token. An empty string replaces the existing token with an empty value.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.deleteWebHook(webHookKey) -> OperationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes an accessible webhook subscription. A missing subscription returns 404.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.webhooks().deleteWebHook(
    "webHookKey",
    DeleteWebHookRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**webHookKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Teams
<details><summary><code>client.teams.createTeam(request) -> Team</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a team with an initial member roster.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.teams().createTeam(
    TeamCreateBody
        .builder()
        .name("name")
        .members(
            Arrays.asList(
                TeamMemberCreate
                    .builder()
                    .build()
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `String` — Display name for the new team.
    
</dd>
</dl>

<dl>
<dd>

**members:** `List<TeamMemberCreate>` — Initial team members. The authenticated creator must be included.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.teams.getTeam(teamKey) -> Team</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a team by key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.teams().getTeam(
    "teamKey",
    GetTeamRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` — Key for the team to return.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.teams.updateTeam(teamKey, request) -> Team</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a team by key. Omitted body fields are left unchanged.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.teams().updateTeam(
    "teamKey",
    TeamUpdateBody
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamKey:** `String` — Key for the team to update.
    
</dd>
</dl>

<dl>
<dd>

**name:** `Optional<String>` — New display name for the team.
    
</dd>
</dl>

<dl>
<dd>

**sharingRestrictedToTeam:** `Optional<Boolean>` — Whether sharing outside the team is restricted.
    
</dd>
</dl>

<dl>
<dd>

**apiKeyCreationRestrictedToOwners:** `Optional<Boolean>` — Whether only team owners can create API keys.
    
</dd>
</dl>

<dl>
<dd>

**mcpAccessRestrictedToOwners:** `Optional<Boolean>` — Whether only team owners can connect to Streak through MCP.
    
</dd>
</dl>

<dl>
<dd>

**automaticallyApproveJoinRequests:** `Optional<Boolean>` — Whether requests to join the team are approved automatically.
    
</dd>
</dl>

<dl>
<dd>

**automaticallySendInvoiceEmails:** `Optional<Boolean>` — Whether invoice emails are sent automatically for this team.
    
</dd>
</dl>

<dl>
<dd>

**emailsToSendInvoiceTo:** `Optional<List<String>>` — Complete replacement for additional invoice-recipient email addresses. Omit to leave unchanged; send an empty set to clear.
    
</dd>
</dl>

<dl>
<dd>

**members:** `Optional<List<TeamMemberUpdate>>` — Complete replacement roster. Omit this property to leave membership unchanged.
    
</dd>
</dl>

<dl>
<dd>

**contactOrgListPermissions:** `Optional<Map<String, Optional<TeamBasedPermissionsUpdate>>>` — Permission updates keyed by system list. Omitted list entries remain unchanged.
    
</dd>
</dl>

<dl>
<dd>

**contactSettings:** `Optional<TeamFieldSettingsUpdate>` — Complete replacement for the team's custom contact fields. Omit to leave unchanged.
    
</dd>
</dl>

<dl>
<dd>

**organizationSettings:** `Optional<TeamFieldSettingsUpdate>` — Complete replacement for the team's custom organization fields. Omit to leave unchanged.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.teams.getCurrentUserTeams() -> TeamListResponseWithPaging</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the teams the current user belongs to, newest first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.teams().getCurrentUserTeams(
    GetCurrentUserTeamsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `Optional<Integer>` — Number of items to return.
    
</dd>
</dl>

<dl>
<dd>

**page:** `Optional<Integer>` — Zero-based page number
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Pipelines Fields
<details><summary><code>client.pipelines.fields.list(pipelineKey) -> List&amp;lt;PipelineField&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the fields in a pipeline in their stored order.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.pipelines().fields().list(
    "pipelineKey",
    ListFieldsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.pipelines.fields.get(pipelineKey, fieldKey) -> PipelineField</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a field by its key within a pipeline.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.pipelines().fields().get(
    "pipelineKey",
    "fieldKey",
    GetFieldsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**fieldKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.pipelines.fields.update(pipelineKey, fieldKey, request) -> PipelineField</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a field's name, default value, options, or AI settings.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.pipelines().fields().update(
    "pipelineKey",
    "fieldKey",
    PipelineFieldUpdate
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**fieldKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**addOnly:** `Optional<Boolean>` — Append dropdown or tag options while retaining existing options. Defaults to false.
    
</dd>
</dl>

<dl>
<dd>

**name:** `Optional<String>` — New field name.
    
</dd>
</dl>

<dl>
<dd>

**defaultValue:** `Optional<String>` — New default value or formula.
    
</dd>
</dl>

<dl>
<dd>

**dropdownSettings:** `Optional<PipelineFieldDropdownSettingsUpdate>` — Dropdown options to apply.
    
</dd>
</dl>

<dl>
<dd>

**tagSettings:** `Optional<PipelineFieldTagSettingsUpdate>` — Tag options to apply.
    
</dd>
</dl>

<dl>
<dd>

**aiSettings:** `Optional<PipelineFieldAiSettingsUpdate>` — AI settings to update.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.pipelines.fields.delete(pipelineKey, fieldKey) -> OperationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a custom field and clears the value from all the pipeline's boxes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.pipelines().fields().delete(
    "pipelineKey",
    "fieldKey",
    DeleteFieldsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**fieldKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.pipelines.fields.create(pipelineKey, request) -> PipelineField</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a custom field in a pipeline.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.pipelines().fields().create(
    "pipelineKey",
    CreateFieldsRequest
        .builder()
        .body(
            PipelineFieldCreate
                .builder()
                .name("name")
                .type(FieldType.TEXT_INPUT)
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `PipelineFieldCreate` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Pipelines Stages
<details><summary><code>client.pipelines.stages.list(pipelineKey) -> Map&amp;lt;String, PipelineStage&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the pipeline's stages keyed by stage key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.pipelines().stages().list(
    "pipelineKey",
    ListStagesRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.pipelines.stages.create(pipelineKey, request) -> PipelineStage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a stage at the end of the pipeline's stage order.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.pipelines().stages().create(
    "pipelineKey",
    PipelineStageCreate
        .builder()
        .name("name")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `String` — Nonempty name of the new stage.
    
</dd>
</dl>

<dl>
<dd>

**color:** `Optional<PipelineStageColor>` — Custom stage colors. Omit or set to null to use the pipeline theme.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.pipelines.stages.get(pipelineKey, stageKey) -> PipelineStage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a stage in a pipeline.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.pipelines().stages().get(
    "pipelineKey",
    "stageKey",
    GetStagesRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**stageKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.pipelines.stages.update(pipelineKey, stageKey, request) -> PipelineStage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the supplied stage name or colors.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.pipelines().stages().update(
    "pipelineKey",
    "stageKey",
    PipelineStageUpdate
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**stageKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `Optional<String>` — Nonempty new stage name.
    
</dd>
</dl>

<dl>
<dd>

**color:** `Optional<PipelineStageColor>` — Custom stage colors. Set both foregroundColor and backgroundColor to empty strings to reset to the pipeline theme.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.pipelines.stages.delete(pipelineKey, stageKey) -> OperationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes an empty stage. The final stage in a pipeline cannot be deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.pipelines().stages().delete(
    "pipelineKey",
    "stageKey",
    DeleteStagesRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pipelineKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**stageKey:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

