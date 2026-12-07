# ShelfCircle design

Yingzi Zhang — CS5610 Section 09 (CRN 21441), individual final project.

ShelfCircle connects Open Library book discovery to persistent reviews, bookmarks, and curated collections.

```mermaid
classDiagram
  class User {
    string username
    string displayName
    string passwordHash
    string email
    string phone
  }
  class ReaderProfile {
    number readingGoal
  }
  class CuratorProfile {
    string specialty
  }
  class ModeratorProfile {
    string moderationFocus
  }
  class Book {
    string workId
    string title
    string sourceUrl
  }
  class Review {
    number rating
    string text
  }
  class Collection {
    string title
    string description
  }
  class Bookmark
  class CollectionItem
  class ModerationAction {
    string reason
  }
  User <|-- ReaderProfile
  User <|-- CuratorProfile
  User <|-- ModeratorProfile
  User "1" --> "0..*" Review : writes
  Book "1" --> "0..*" Review : receives
  CuratorProfile "1" --> "0..*" Collection : curates
  User "1" --> "0..*" Bookmark : saves
  Book "1" --> "0..*" Bookmark : saved in
  Collection "1" --> "0..*" CollectionItem : contains
  Book "1" --> "0..*" CollectionItem : included in
  ModeratorProfile "1" --> "0..*" ModerationAction : records
```

The three role profiles are distinct Mongoose discriminator models in the common users collection. User-to-Review and Book-to-Review are one-to-many. Bookmark implements the User-to-Book many-to-many relationship; CollectionItem implements Collection-to-Book.

Next.js/React and Zustand provide the client. Express validates input, session identity, record ownership, and role permissions. MongoDB stores application records and sessions. The remote catalog proxy requests actual Open Library search/results and work details with caching and throttling; local Book records preserve relationships to community content. Search criteria stay in the URL.

Visitors can search, read details, and visit public profiles without signing in. Readers save/review books; Curators publish collections; Moderators remove inappropriate content with a recorded reason. Only the account owner receives private contact fields. Moderator is not available in public registration.

[Full design decisions and user guide](https://github.com/LindseyZ1205/shelfcircle-client/blob/codex/open-ended/docs/Design.md) · [Client README](https://github.com/LindseyZ1205/shelfcircle-client) · [Server repository](https://github.com/LindseyZ1205/shelfcircle-server)

Codex generated implementation and documentation at the student's request. This disclosure does not claim independent authorship or establish permission under course policy.