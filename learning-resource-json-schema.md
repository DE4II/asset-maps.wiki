Learning Resource (LR) Schema

A Learning Resource (LR) represents a downloadable piece of educational content.
Each LR includes metadata describing its identity, format, rights, and access details.
All fields are mandatory to ensure completeness and interoperability.

Schema Description 

| Field            | Type                | Description                                                | Constraints                                                                                                   |
| ---------------- | ------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **id**           | `string`            | Globally unique identifier for the LR                      | Must be unique across all resources                                                                           |
| **title**        | `string`            | Title of the learning resource                             | Non-empty                                                                                                     |
| **description**  | `string`            | Description of the LR’s contents                           | Non-empty                                                                                                     |
| **copyright**    | `string`            | License type (e.g., *Creative Commons* or *Public Domain*) | Must be one of `["CC BY", "CC BY-SA", "CC BY-NC", "CC BY-ND", "CC BY-NC-SA", "CC BY-NC-ND", "Public Domain"]` |
| **publisher**    | `string`            | Name of the publishing organization or author              | Non-empty                                                                                                     |
| **content-type** | `string`            | The type of downloadable content                           | Must be one of `["audio", "video", "pdf"]`                                                                    |
| **url**          | `string`            | Direct URL to download or access the LR                    | Must be a valid URL                                                                                           |
| **icon**         | `string`            | URL of an icon representing the LR                         | Must be a valid URL                                                                                           |
| **keywords**     | `array` of `string` | List of keywords associated with the LR                    | Must contain at least one keyword        
                                                                     |

JSON Schema

{This Learning Resource Schema provides a consistent structure for describing educational assets, ensuring:

Interoperability across repositories

Discoverability through standardized metadata

Transparency via explicit licensing and access information

By adhering to this schema, digital education initiatives can catalog, share, and reuse resources effectively across platforms.
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.org/schemas/learning-resource.json",
  "title": "Learning Resource",
  "type": "object",
  "required": [
    "id",
    "title",
    "description",
    "copyright",
    "publisher",
    "content-type",
    "url",
    "icon",
    "keywords"
  ],
  "properties": {
    "id": {
      "type": "string",
      "description": "Globally unique identifier for the learning resource."
    },
    "title": {
      "type": "string",
      "description": "Title of the learning resource."
    },
    "description": {
      "type": "string",
      "description": "Detailed description of the resource."
    },
    "copyright": {
      "type": "string",
      "enum": [
        "CC BY",
        "CC BY-SA",
        "CC BY-NC",
        "CC BY-ND",
        "CC BY-NC-SA",
        "CC BY-NC-ND",
        "Public Domain"
      ],
      "description": "License type under which the resource is released."
    },
    "publisher": {
      "type": "string",
      "description": "Publisher or author of the resource."
    },
    "content-type": {
      "type": "string",
      "enum": ["audio", "video", "pdf"],
      "description": "Type of downloadable content."
    },
    "url": {
      "type": "string",
      "format": "uri",
      "description": "URL to download or access the learning resource."
    },
    "icon": {
      "type": "string",
      "format": "uri",
      "description": "URL of an icon representing the learning resource."
    },
    "keywords": {
      "type": "array",
      "items": { "type": "string" },
      "minItems": 1,
      "description": "List of keywords describing the resource."
    }
  },
  "additionalProperties": false
}


Sample Learning Resource

Derived from the DE4II Assest Maps Project Sample:

{
  "id": "lr-0001",
  "title": "Introduction to Asset Mapping for Inclusive Innovation",
  "description": "This resource introduces the concept of asset mapping and explains how communities can identify and leverage local assets to foster inclusive innovation.",
  "copyright": "CC BY-SA",
  "publisher": "DE4II Project Consortium",
  "content-type": "pdf",
  "url": "https://de4ii.github.io/assets/resources/asset-mapping-introduction.pdf",
  "icon": "https://de4ii.github.io/assets/icons/asset-mapping-icon.png",
  "keywords": ["asset mapping", "inclusive innovation", "community development", "education"]
}


Summary
This Learning Resource Schema provides a consistent structure for describing educational assets, ensuring:

Interoperability across repositories

Discoverability through standardized metadata

Transparency via explicit licensing and access information

By adhering to this schema, digital education initiatives can catalog, share, and reuse resources effectively across platforms.