## Breaking Changes in v3.0.0

### Types which have been removed

#### `LanguageServer.Parameters` namespace

* `_Void`

#### `LanguageServer.Json` namespace

* `JsonDataType`
* `JsonElement`
* `EitherTag`
* `Either<TLeft, TRight>`
* `ArrayOrObject<TElement, TObject>`
* `NumberOrObject<TNumber, TObject>`
* `StringOrObject<TObject>`

### Types whose namespace have been changed

#### from `LanguageServer.Parameters` to `LanguageServer.Parameters.General`

* `TextDocumentSyncKind`

#### from `LanguageServer.Parameters` to `LanguageServer.Parameters.Client`

* `DocumentFilter`
* `TextDocumentRegistrationOptions`

#### from `LanguageServer.Parameters.TextDocument` to `LanguageServer.Parameters.Client`

* `CodeLensRegistrationOptions`
* `CompletionRegistrationOptions`
* `DocumentLinkRegistrationOptions`
* `DocumentOnTypeFormattingRegistrationOptions`
* `SignatureHelpRegistrationOptions`
* `TextDocumentChangeRegistrationOptions`
* `TextDocumentSaveRegistrationOptions`

### Types whose member types have been changed

#### `LanguageServer` namespace

* `ServiceConnection` ( `Completion` method, `GotoDefinition` method )

#### `LanguageServer.Server` namespace

* `TextDocumentServiceTemplate` ( `Completion` method, `GotoDefinition` method )

#### `LanguageServer.Parameters.Client` namespace

* `Registration` ( `registerOptions` property )

#### `LanguageServer.Parameters.General` namespace

* `ServerCapabilities` ( `textDocumentSync` property )

#### `LanguageServer.Parameters.TextDocument` namespace

* `Hover` ( `contents` property )
