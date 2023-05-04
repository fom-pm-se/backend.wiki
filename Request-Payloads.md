# Klasse: ChangeSettingDto

Die Klasse `ChangeSettingDto` repräsentiert die Daten für die Änderung einer Einstellung.

## Attribute

- `technicalName` : String - Der technische Name der Einstellung.
- `active` : boolean - Gibt an, ob die Einstellung aktiv ist oder nicht.

## Methoden

- `ChangeSettingDto()` - Standard-Konstruktor, um eine neue Instanz der Klasse zu erstellen.
- `ChangeSettingDto(technicalName:String, active:boolean)` - Konstruktor, um eine neue Instanz der Klasse mit gegebenen Attributen zu erstellen.
- `getTechnicalName():String` - Gibt den technischen Namen der Einstellung zurück.
- `isActive():boolean` - Gibt zurück, ob die Einstellung aktiv ist oder nicht.
- `setTechnicalName(technicalName:String):void` - Setzt den technischen Namen der Einstellung.
- `setActive(active:boolean):void` - Setzt, ob die Einstellung aktiv ist oder nicht.

## Annotationen

- `@Data` - Generiert Getter- und Setter-Methoden für alle Attribute.
- `@Getter` - Generiert Getter-Methoden für alle Attribute.
- `@Setter` - Generiert Setter-Methoden für alle Attribute.
- `@NoArgsConstructor` - Generiert einen Standard-Konstruktor.
- `@AllArgsConstructor` - Generiert einen Konstruktor, der alle Attribute initialisiert.
- `@Builder` - Generiert einen Builder für die Klasse.

---

# Klasse: ChangeUserDto

Die Klasse `ChangeUserDto` repräsentiert die Daten für die Änderung eines Benutzers.

## Attribute

- `firstname` : String - Der Vorname des Benutzers.
- `lastname` : String - Der Nachname des Benutzers.
- `username` : String - Der Benutzername des Benutzers.

## Methoden

- `ChangeUserDto()` - Standard-Konstruktor, um eine neue Instanz der Klasse zu erstellen.
- `ChangeUserDto(firstname:String, lastname:String, username:String)` - Konstruktor, um eine neue Instanz der Klasse mit gegebenen Attributen zu erstellen.
- `getFirstname():String` - Gibt den Vornamen des Benutzers zurück.
- `getLastname():String` - Gibt den Nachnamen des Benutzers zurück.
- `getUsername():String` - Gibt den Benutzernamen des Benutzers zurück.
- `setFirstname(firstname:String):void` - Setzt den Vornamen des Benutzers.
- `setLastname(lastname:String):void` - Setzt den Nachnamen des Benutzers.
- `setUsername(username:String):void` - Setzt den Benutzernamen des Benutzers.

## Annotationen

- `@Data` - Generiert Getter- und Setter-Methoden für alle Attribute.
- `@Getter` - Generiert Getter-Methoden für alle Attribute.
- `@Setter` - Generiert Setter-Methoden für alle Attribute.
- `@NoArgsConstructor` - Generiert einen Standard-Konstruktor.
- `@AllArgsConstructor` - Generiert einen Konstruktor, der alle Attribute initialisiert.
- `@Builder` - Generiert einen Builder für die Klasse.
- `@NotNull` - Gibt an, dass die Attribute `firstname`, `lastname` und `username` nicht null sein dürfen.

---

# Klasse: CreatePartnerDto

Die Klasse `CreatePartnerDto` repräsentiert die Daten für die Erstellung eines Partners.

## Attribute

- `address` : String - Die Adresse des Partners.
- `name` : String - Der Name des Partners.
- `phoneNumber` : String - Die Telefonnummer des Partners.
- `type` : PartnerType - Der Typ des Partners.

## Methoden

- `CreatePartnerDto()` - Standard-Konstruktor, um eine neue Instanz der Klasse zu erstellen.
- `CreatePartnerDto(address:String, name:String, phoneNumber:String, type:PartnerType)` - Konstruktor, um eine neue Instanz der Klasse mit gegebenen Attributen zu erstellen.
- `getAddress():String` - Gibt die Adresse des Partners zurück.
- `getName():String` - Gibt den Namen des Partners zurück.
- `getPhoneNumber():String` - Gibt die Telefonnummer des Partners zurück.
- `getType():PartnerType` - Gibt den Typ des Partners zurück.
- `setAddress(address:String):void` - Setzt die Adresse des Partners.
- `setName(name:String):void` - Setzt den Namen des Partners.
- `setPhoneNumber(phoneNumber:String):void` - Setzt die Telefonnummer des Partners.
- `setType(type:PartnerType):void` - Setzt den Typ des Partners.
- `toPartner():Partner` - Konvertiert die Daten des DTOs in ein Partner-Objekt.

## Annotationen

- `@Data` - Generiert Getter- und Setter-Methoden für alle Attribute.
- `@Getter` - Generiert Getter-Methoden für alle Attribute.
- `@Setter` - Generiert Setter-Methoden für alle Attribute.
- `@NoArgsConstructor` - Generiert einen Standard-Konstruktor.
- `@AllArgsConstructor` - Generiert einen Konstruktor, der alle Attribute initialisiert.
- `@Builder` - Generiert einen Builder für die Klasse.

---

# Klasse: ResetPasswordDto

Die Klasse `ResetPasswordDto` repräsentiert die Daten für das Zurücksetzen eines Passworts.

## Attribute

- `oldPassword` : String - Das alte Passwort.
- `newPassword` : String - Das neue Passwort.
- `passwordRepeat` : String - Das neue Passwort zur Bestätigung.

## Methoden

- `ResetPasswordDto()` - Standard-Konstruktor, um eine neue Instanz der Klasse zu erstellen.
- `ResetPasswordDto(oldPassword:String, newPassword:String, passwordRepeat:String)` - Konstruktor, um eine neue Instanz der Klasse mit gegebenen Attributen zu erstellen.
- `getOldPassword():String` - Gibt das alte Passwort zurück.
- `getNewPassword():String` - Gibt das neue Passwort zurück.
- `getPasswordRepeat():String` - Gibt das neue Passwort zur Bestätigung zurück.
- `setOldPassword(oldPassword:String):void` - Setzt das alte Passwort.
- `setNewPassword(newPassword:String):void` - Setzt das neue Passwort.
- `setPasswordRepeat(passwordRepeat:String):void` - Setzt das neue Passwort zur Bestätigung.

## Annotationen

- `@Data` - Generiert Getter- und Setter-Methoden für alle Attribute.
- `@Getter` - Generiert Getter-Methoden für alle Attribute.
- `@Setter` - Generiert Setter-Methoden für alle Attribute.
- `@NoArgsConstructor` - Generiert einen Standard-Konstruktor.
- `@AllArgsConstructor` - Generiert einen Konstruktor, der alle Attribute initialisiert.