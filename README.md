# Google-OSINT-Google-Fu-Complete-Syntax-Techniques-Reference
A complete guide to Google OSINT also called Gogle FU 

### Exact match

`"exact phrase"`

- Forces word order and spelling
    
- Crucial for names, leaked strings, quotes, usernames
    

---

### Exclude terms

`keyword -exclude`

`apple -fruit`

---

### OR (must be uppercase)

`term1 OR term2`

`resume OR cv "john smith"`

---

### Grouping (parentheses)

`(term1 OR term2) term3`

`(site:github.com OR site:gitlab.com) api_key`

---

### Wildcard

`"john * smith"`

- Matches one or more unknown words
    
- Excellent for partial quotes, names, slogans
    

---

## 2. Site & Domain Intelligence

### Single site

`site:example.com`

### Subdomains (implicit)

`site:gov.uk`

### Exclude a site

`query -site:facebook.com`

### Multiple sites

`(site:twitter.com OR site:linkedin.com)`

---

### TLD-based targeting

`site:.mil site:.gov site:.edu site:.ru site:.cn`

Useful for geopolitical or regional OSINT.

---

## 3. File & Document Discovery (High Value)

### File types

`filetype:pdf filetype:xls filetype:xlsx filetype:csv filetype:doc filetype:docx filetype:ppt filetype:txt filetype:log filetype:sql`

### Examples

`filetype:pdf "internal use only" filetype:xls email password filetype:csv site:gov`

---

### Sensitive / leaked document hunting

`filetype:pdf confidential filetype:xlsx "do not distribute" filetype:docx "private and confidential"`

---

## 4. URL & Page Structure Intelligence

### URL contains

`inurl:admin inurl:login inurl:dashboard inurl:config inurl:backup`

### Title contains

`intitle:index of intitle:login intitle:dashboard`

### Text contains

`intext:"password" intext:"internal only"`

---

### Directory listing discovery

`intitle:"index of"`

Advanced:

`intitle:"index of" "parent directory" intitle:"index of" backup`

---

## 5. Cache, History & Deleted Content

### Google cache

`cache:example.com`

### Cached page

`cache:example.com/page`

Uses:

- Deleted pages
    
- Modified content
    
- Takedowns
    

---

### Related sites

`related:example.com`

Uses:

- Competitor discovery
    
- Sister companies
    
- Shared infrastructure
    

---

## 6. Date & Time-Based OSINT

### UI filtering (preferred)

Tools → Time → Custom range

### Approximate date ranges

`2022..2024 "company name"`

---

## 7. Personal OSINT (People, Emails, Usernames)

### Email discovery

`"@gmail.com" "john smith" site:company.com "@company.com"`

### Username pivoting

`"username123" "username123" -site:twitter.com`

### Resume / CV hunting

`filetype:pdf resume "john smith" filetype:doc cv "software engineer"`

### Phone numbers

`"555-123-4567" "+44 7700"`

---

## 8. Social Media OSINT via Google

### Facebook

`site:facebook.com "works at" "company" site:facebook.com "lives in"`

### LinkedIn

`site:linkedin.com/in "cybersecurity"`

### Twitter / X

`site:twitter.com "username" site:twitter.com "@handle"`

---

## 9. Infrastructure & Security OSINT (Advanced)

**Public data only. Do not exploit.**

### Exposed credentials patterns

`filetype:env DB_PASSWORD filetype:yaml api_key filetype:json "access_token"`

### Configuration files

`inurl:.env inurl:config filetype:ini filetype:yml`

---

### Cloud storage exposure

`site:s3.amazonaws.com "company name" site:blob.core.windows.net site:storage.googleapis.com`

---

### IP addresses

`"8.8.8.8"`

### Subdomain discovery

`site:*.example.com`

(Combine with keywords; Google handles wildcards loosely.)

---

## 10. Images & Visual OSINT

### Image targeting

`site:example.com filetype:jpg`

### Reverse image search

- Google Images → upload image
    
- Or paste image URL
    

Uses:

- Location identification
    
- Profile image reuse
    
- Sockpuppet detection
    

---

## 11. Google Hacking / Dorking

### Common patterns

`intitle:"index of" password inurl:admin login filetype:log error filetype:sql dump`

### Complex combinations

`(site:gov OR site:mil) filetype:xlsx "email"`

---

## 12. Undocumented / Observed Behaviors

- PDFs often rank higher than HTML
    
- Older content can be surfaced with:
    

`site:example.com "© 2012"`

- Misspellings reveal leaks:
    

`passwrod credntials`

---

## 13. Operational OSINT Tips

- Use incognito or clean browser profiles
    
- Rotate queries (Google rate-limits aggressive dorking)
    
- Combine with:
    
    - Google Alerts
        
    - Google Translate
        
    - Google Maps / Earth
        
- Always corroborate with secondary sources
    

---

## 14. Legal & Ethical Notes

- Access publicly available information only
    
- Do not authenticate, bypass, or exploit
    
- Document sources and timestamps
