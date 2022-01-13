https://validator.schema.org/

## Général
- Page https://schema.org/Article
- Administrateur https://schema.org/Person

## Actualité
- Post https://schema.org/NewsArticle
  - headline
  - url
  - datePublished
  - description
  - articleBody
  - https://schema.org/Person
  - https://schema.org/articleSection
- Category https://schema.org/articleSection
- Author https://schema.org/Person

## Formation
- Program https://schema.org/EducationalOccupationalCredential
  - name
  - articleBody
- Teacher https://schema.org/Person

## Revue
- Journal https://schema.org/Periodical ? 
  - name
  - image
  - issn
- Volume https://schema.org/PublicationVolume
  - name 
  - image
  - author
  - datePublished
  - articleBody
  - keywords
  - hasPart | https://schema.org/PublicationIssue
- Article https://schema.org/PublicationIssue
  - name
  - author
  - datePublished
  - description
  - articleBody
  - keywords
  - inLanguage
  - isPartOf | https://schema.org/PublicationVolume
- Person https://schema.org/Person