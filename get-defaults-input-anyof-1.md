# Untitled undefined type in get-defaults input Schema

```txt
http://schema.nethserver.org/samba/get-defaults-input.json#/anyOf/1
```



| Abstract            | Extensible | Status         | Identifiable | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                        |
| :------------------ | :--------- | :------------- | :----------- | :---------------- | :-------------------- | :------------------ | :-------------------------------------------------------------------------------- |
| Can be instantiated | No         | Unknown status | No           | Forbidden         | Allowed               | none                | [get-defaults-input.json\*](samba/get-defaults-input.json "open original schema") |

## 1 Type

unknown

# 1 Properties

| Property                | Type          | Required | Nullable       | Defined by                                                                                                                                                          |
| :---------------------- | :------------ | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [provision](#provision) | Not specified | Optional | cannot be null | [get-defaults input](get-defaults-input-anyof-1-properties-provision.md "http://schema.nethserver.org/samba/get-defaults-input.json#/anyOf/1/properties/provision") |

## provision



`provision`

* is optional

* Type: unknown

* cannot be null

* defined in: [get-defaults input](get-defaults-input-anyof-1-properties-provision.md "http://schema.nethserver.org/samba/get-defaults-input.json#/anyOf/1/properties/provision")

### provision Type

unknown

### provision Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value           | Explanation |    |    |
| :-------------- | :---------- | :- | :- |
| `"join-domain"` |             |
| `"join-member"` |             |
