## UGimagine: One stop shop for images
This website is my attempt at making a one stop Shop for image operations 

![image](https://github.com/user-attachments/assets/77416f8f-552e-4e9b-81cc-78742abffa55)


### Objective:
Implementing all features without any s3 bucket and such paid means such that it can be referenced by anyone playing with images

### Setup:
Copy `.env.example` to `.env` and fill in your Imgur client ID:
- `IMGUR_CLIENT_ID` — used server-side by the upload API route
- `NEXT_PUBLIC_IMGUR_CLIENT_ID` — used client-side by the QR page (exposed to the browser)
