Learning Resource Collection (LRC) Schema

A Learning Resource Collection (LRC) is a structured aggregation of multiple Learning Resources (LRs) — digital, downloadable educational assets.
Each LRC represents a curated set of related learning materials, categorized and maintained by a curator or organization.

This article defines the JSON Schema for an LRC and provides guidance on its structure and required fields.

Definition
A Learning Resource Collection (LRC) is composed of six mandatory elements:

| Field           | Type                | Description                                                                                                                                                    | Constraints                                                              |
| --------------- | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **id**          | `string`            | Globally unique identifier for the collection.                                                                                                                 | Must be unique across all collections.                                   |
| **title**       | `string`            | Title of the collection.                                                                                                                                       | Defaults to `"Learning Resource Collection"` if not otherwise specified. |
| **description** | `string`            | Describes the collection and its educational purpose.                                                                                                          | Non-empty.                                                               |
| **curator**     | `string`            | The curator, organization, or individual responsible for maintaining the collection.                                                                           | Non-empty.                                                               |
| **category**    | `string`            | The category or theme of the collection.                                                                                                                       | Non-empty.                                                               |
| **lrs**         | `array` of `object` | List of Learning Resource (LR) objects following the [Learning Resource JSON Schema](https://github.com/DE4II/asset-maps/wiki/learning-resource-json-schema/). | Must contain one or more valid LR objects.                               |


JSON Schema

{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.org/schemas/learning-resource-collection.json",
  "title": "Learning Resource Collection",
  "type": "object",
  "required": [
    "id",
    "title",
    "description",
    "curator",
    "category",
    "lrs"
  ],
  "properties": {
    "id": {
      "type": "string",
      "description": "Globally unique identifier for the Learning Resource Collection."
    },
    "title": {
      "type": "string",
      "description": "Title of the Learning Resource Collection.",
      "default": "Learning Resource Collection"
    },
    "description": {
      "type": "string",
      "description": "Detailed description of the collection and its educational scope."
    },
    "curator": {
      "type": "string",
      "description": "Curator or organization responsible for the collection."
    },
    "category": {
      "type": "string",
      "description": "Category or theme of the Learning Resources in this collection."
    },
    "lrs": {
      "type": "array",
      "description": "List of Learning Resources in the collection.",
      "minItems": 1,
      "items": {
        "$ref": "https://example.org/schemas/learning-resource.json"
      }
    }
  },
  "additionalProperties": false
}


Example Sample Learning Resource Collection 

{
  "id": "lrc-0001",
  "title": "Community Innovation Resources",
  "description": "A curated collection of learning materials on community-driven innovation and asset mapping for sustainable development.",
  "curator": "DE4II Project Consortium",
  "category": "Community Development",
  "lrs": [
    {
      "id": "lr-0001",
      "title": "Introduction to Asset Mapping for Inclusive Innovation",
      "description": "This resource introduces asset mapping and how communities can leverage local resources for inclusive growth.",
      "copyright": "CC BY-SA",
      "publisher": "DE4II Project Consortium",
      "content-type": "pdf",
      "url": "https://de4ii.github.io/assets/resources/asset-mapping-introduction.pdf",
      "icon": "https://de4ii.github.io/assets/icons/asset-mapping-icon.png",
      "keywords": ["asset mapping", "inclusive innovation", "community development"]
    },
    {
      "id": "lr-0002",
      "title": "Participatory Mapping Workshop Guide",
      "description": "A step-by-step guide for facilitating participatory mapping sessions in local communities.",
      "copyright": "CC BY-NC-SA",
      "publisher": "DE4II Learning Lab",
      "content-type": "pdf",
      "url": "https://de4ii.github.io/assets/resources/participatory-mapping-guide.pdf",
      "icon": "https://de4ii.github.io/assets/icons/mapping-guide-icon.png",
      "keywords": ["participation", "mapping", "community learning"]
    }
  ]
}


Summary 

The Learning Resource Collection Schema provides a consistent, structured way to group and describe educational content:

Ensures standardized metadata for curation and sharing

Facilitates discoverability across repositories and platforms

Encourages reusability and open collaboration through Creative Commons licensing

By adopting this schema, organizations and educators can create interoperable collections that align with open education and digital learning standards.