# Klasse: Auditable

Die Klasse `Auditable` repräsentiert eine Basisklasse für alle Klassen, die eine Audit-Funktionalität benötigen.

## Attribute

- `createdBy` : String - Der Benutzer, der die Entität erstellt hat.
- `updatedByUser` : String - Der Benutzer, der die Entität zuletzt aktualisiert hat.
- `creationTime` : LocalDateTime - Das Datum und die Uhrzeit der Erstellung der Entität.
- `updateTime` : LocalDateTime - Das Datum und die Uhrzeit der letzten Aktualisierung der Entität.

## Methoden

- `Auditable()` - Konstruktor, um eine neue Instanz der Klasse zu erstellen.
- `getCreatedBy():String` - Gibt den Benutzer zurück, der die Entität erstellt hat.
- `getUpdatedByUser():String` - Gibt den Benutzer zurück, der die Entität zuletzt aktualisiert hat.
- `getCreationTime():LocalDateTime` - Gibt das Datum und die Uhrzeit der Erstellung der Entität zurück.
- `getUpdateTime():LocalDateTime` - Gibt das Datum und die Uhrzeit der letzten Aktualisierung der Entität zurück. 

## Annotationen

- `@MappedSuperclass` - Kennzeichnet die Klasse als Basisklasse für alle Klassen, die eine Audit-Funktionalität benötigen.
- `@Getter` - Generiert Getter-Methoden für alle Attribute.
- `@Setter` - Generiert Setter-Methoden für alle Attribute.
- `@EntityListeners(AuditingEntityListener.class)` - Gibt an, dass die AuditingEntityListener-Klasse als Listener für die Entitätsereignisse dieser Klasse verwendet wird.
- `@CreatedBy` - Markiert das Attribut als das Attribut, das den Benutzer enthält, der die Entität erstellt hat.
- `@LastModifiedBy` - Markiert das Attribut als das Attribut, das den Benutzer enthält, der die Entität zuletzt aktualisiert hat.
- `@CreatedDate` - Markiert das Attribut als das Attribut, das das Datum und die Uhrzeit der Erstellung der Entität enthält.
- `@LastModifiedDate` - Markiert das Attribut als das Attribut, das das Datum und die Uhrzeit der letzten Aktualisierung der Entität enthält.