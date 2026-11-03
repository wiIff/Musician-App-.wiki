# Extracting my client requirements 

## Functional Requirements
- List various playlists/albums in an organised manor
- Have functionality for users to interact with specific artists and view their discography
- Allows for searching of songs, albums, artists, playlists etc
- Allow for music to be played, showcasing to the user how far through the song it is
- Allow for users to create and modify their own playlists
- Feature brand specific styling and typography

### Non-essential Functional requirements
- Could feature an authentication system 
- Could include extra account details, such as a public profile
- Allow for the user to customise some level of the site appearance/layout
- Include an overlay widget to display and allow for control over what song is playing even while a different tab is open

## Non-Functional Requirements
- Must be optimised for high performance & SEO (mobile first design, wepb images with jpeg/png fallbacks, lazy loading where suitable)
- Secure encryption of user account details and personal information (likely using django's build in PBKDF2 & SHA-256)
- Follow secure coding practices and making the codebase readable + scaleable)
- The system should include responsive design for every size of viewport (media queries)

## Domain Requirements 
- Must be compliant with relevant privacy legislation including GDPR & Data Protection Act (Cookie Consent, Data Subject rights, a written privacy policy in the terms and conditions of the site)
- Must be compliant with accessibility regulation including the WCAG 2.2, the Equality Act 2010 & the Accessibility Regulations 2018 (descriptive alt text on all images, screen reader compatibility labels, acceptable colour contrast levels.