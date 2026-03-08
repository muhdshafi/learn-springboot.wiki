# Design Option Choosen
* Lazy Loading (FetchType.LAZY): ensured that when you load a Folder, Hibernate doesn't automatically fetch all 10,000 documents inside it unless you specifically ask.
* Cascading (CascadeType.ALL / REMOVE): automated the "Cleanup" logic. When a folder is deleted, its children are handled automatically by the DB or JPA.
* The N+1 problem occurs when you fetch 1 list (1 query) and then trigger a separate query for the children of each item (N queries). In our current Tree logic, we rely on Hibernate's Batch Fetching or join-fetching to mitigate this, though for massive trees, a custom @Query with JOIN FETCH is the  optimization.

# JPA
##The Core JPA Annotations
### @Entity
Tells Hibernate that this Java class is a "mapped" object. It means every instance of this class represents a row in your database.
### @Table(name = "tags")
Explicitly maps the class to the tags table. Without this, Hibernate might default to the class name (which is fine here, but explicit naming is a professional best practice).
### @Id & @GeneratedValue
Defines the Primary Key. Using IDENTITY tells PostgreSQL to use its own SERIAL or IDENTITY column to handle the ID incrementing, which is safer for concurrent inserts.
### @Column(unique = true, nullable = false)
Tell hibernate that this field is a column and its constraints

## The Relationship
In a Many-to-Many relationship, one side must "own" the relationship, and the other side must be the "inverse."
### @ManyToMany(mappedBy = "tags")
``` java
    @ManyToMany(mappedBy = "tags")
    private Set<Document> documents = new HashSet<>();
```
* By saying mappedBy = "tags", you are telling Hibernate: "Don't look here for the junction table configuration. Go look at the tags field inside the Document class."
* Why use Set?: We use Set<Document> instead of List because a document shouldn't be linked to the same tag twice. Sets automatically handle uniqueness at the Java level.
### @JoinTable
Define the junction table for relationship.
``` java
    @ManyToMany(cascade = {CascadeType.PERSIST, CascadeType.MERGE})
    @JoinTable(
        name = "document_tags",
        joinColumns = @JoinColumn(name = "document_id"),
        inverseJoinColumns = @JoinColumn(name = "tag_id")
    )
    private Set<Tag> tags = new HashSet<>();
```
* name = "document_tags": This tells Hibernate exactly what to call the link table in PostgreSQL.
* joinColumns: Refers to the "Current" entity (document_id).
* inverseJoinColumns: Refers to the "Other" entity (tag_id).
* didn't use CascadeType.ALL, Because, If you delete a Document, you want to delete the link to the tag, but you do not want to delete the Tag itself (other documents might still be using it).
* PERSIST & MERGE: This allows you to say: "If I save a new Document with a brand new Tag object inside it, go ahead and save that Tag to the DB too."
### FetchType.LAZY
``` java
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "folder_id")
    private Folder folder;
```
* @ManyToOne(fetch = FetchType.LAZY): By default, @ManyToOne is EAGER (it fetches the folder every single time). By switching to LAZY, you ensure that if you are just listing document titles, the app doesn't waste resources fetching the entire Folder object from the database unless you call document.getFolder().

### Automated Auditing
``` java
    @CreationTimestamp
    private LocalDateTime createdAt;

    @UpdateTimestamp
    private LocalDateTime updatedAt;
```
* @CreationTimestamp & @UpdateTimestamp: These are Hibernate annotations that handle the "boring" work. You don't have to manually set the dates in your Java code; the framework handles it during the SQL INSERT and UPDATE phases.

### Sync Method
``` java
    public void addTag(Tag tag) {
        this.tags.add(tag);
        tag.getDocuments().add(this);
    }
```
In Java, if you only add the tag to the document's set, the Tag object in memory doesn't know it has a new document. This "Bidirectional Sync" ensures that both sides of the relationship are updated in memory immediately. Without this, you can run into weird bugs where your unit tests fail because the "other side" of the relationship is empty.











