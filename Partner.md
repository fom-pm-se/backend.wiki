# Klasse: Partner

Die Klasse `Partner` repräsentiert einen Partner im CRM-System.

## Attribute

- `id` : Long - Die eindeutige Identifikationsnummer des Partners.
- `name` : String - Der Name des Partners.
- `address` : String - Die Adresse des Partners.
- `phoneNumber` : String - Die Telefonnummer des Partners.
- `type` : PartnerType - Der Typ des Partners.

## Methoden

- `Partner()` - Standard-Konstruktor, um eine neue Instanz der Klasse zu erstellen.
- `Partner(name:String, address:String, phoneNumber:String, type:PartnerType)` - Konstruktor, um eine neue Instanz der Klasse mit gegebenen Attributen zu erstellen.
- `fromDto(dto:CreatePartnerDto):Partner` - Erstellt eine neue Instanz der Klasse aus einem `CreatePartnerDto` Objekt.
- `getId():Long` - Gibt die ID des Partners zurück.
- `getName():String` - Gibt den Namen des Partners zurück.
- `getAddress():String` - Gibt die Adresse des Partners zurück.
- `getPhoneNumber():String` - Gibt die Telefonnummer des Partners zurück.
- `getType():PartnerType` - Gibt den Typ des Partners zurück.
- `setName(name:String):void` - Setzt den Namen des Partners.
- `setAddress(address:String):void` - Setzt die Adresse des Partners.
- `setPhoneNumber(phoneNumber:String):void` - Setzt die Telefonnummer des Partners.
- `setType(type:PartnerType):void` - Setzt den Typ des Partners.

## Annotationen

- `@Entity` - Kennzeichnet die Klasse als JPA-Entität.
- `@Getter` - Generiert Getter-Methoden für alle Attribute.
- `@Setter` - Generiert Setter-Methoden für alle Attribute.
- `@NoArgsConstructor` - Generiert einen Standard-Konstruktor.
- `@AllArgsConstructor` - Generiert einen Konstruktor, der alle Attribute initialisiert.
- `@Builder` - Generiert einen Builder für die Klasse.
- `@Id` - Kennzeichnet das Attribut als die ID der Entität.
- `@SequenceGenerator` - Definiert eine Sequenz für die Generierung von IDs.
- `@GeneratedValue` - Gibt an, dass die ID automatisch generiert wird.
- `@Enumerated(EnumType.STRING)` - Definiert, dass der Typ des Partners als ein String gespeichert wird.