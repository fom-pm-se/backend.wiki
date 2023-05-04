# Klasse: Setting

Die Klasse `Setting` repräsentiert eine Einstellung im CRM-System.

## Attribute

- `id` : Long - Die eindeutige Identifikationsnummer der Einstellung.
- `technicalName` : String - Der technische Name der Einstellung.
- `name` : String - Der Name der Einstellung.
- `description` : String - Eine Beschreibung der Einstellung.
- `active` : boolean - Gibt an, ob die Einstellung aktiv ist oder nicht.

## Methoden

- `Setting()` - Standard-Konstruktor, um eine neue Instanz der Klasse zu erstellen.
- `Setting(technicalName:String, name:String, description:String, active:boolean)` - Konstruktor, um eine neue Instanz der Klasse mit gegebenen Attributen zu erstellen.
- `getId():Long` - Gibt die ID der Einstellung zurück.
- `getTechnicalName():String` - Gibt den technischen Namen der Einstellung zurück.
- `getName():String` - Gibt den Namen der Einstellung zurück.
- `getDescription():String` - Gibt die Beschreibung der Einstellung zurück.
- `isActive():boolean` - Gibt zurück, ob die Einstellung aktiv ist oder nicht.
- `setTechnicalName(technicalName:String):void` - Setzt den technischen Namen der Einstellung.
- `setName(name:String):void` - Setzt den Namen der Einstellung.
- `setDescription(description:String):void` - Setzt die Beschreibung der Einstellung.
- `setActive(active:boolean):void` - Setzt, ob die Einstellung aktiv ist oder nicht.

## Annotationen

- `@Entity` - Kennzeichnet die Klasse als JPA-Entität.
- `@Getter` - Generiert Getter-Methoden für alle Attribute.
- `@Setter` - Generiert Setter-Methoden für alle Attribute.
- `@NoArgsConstructor` - Generiert einen Standard-Konstruktor.
- `@AllArgsConstructor` - Generiert einen Konstruktor, der alle Attribute initialisiert.
- `@Builder` - Generiert einen Builder für die Klasse.
- `@SequenceGenerator` - Definiert eine Sequenz für die Generierung von IDs.
- `@GeneratedValue` - Gibt an, dass die ID automatisch generiert wird.
- `@Id` - Kennzeichnet das Attribut als die ID der Entität.