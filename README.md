# Magaba Secondary School Website

A responsive static website built with HTML5, CSS3 and vanilla JavaScript.

## Run locally
From this folder, run:
```bash
python3 -m http.server 8000
```
Open `http://localhost:8000`.

## Publish with GitHub Pages
1. Create a GitHub repository and upload all files and folders in this project.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then Save.

## Accuracy and verification
The site uses information from the school's publicly accessible blog, NECTA results and TAMISEMI records. See `SCHOOL-INFORMATION-SOURCES.md`.
Some school details are historical and should be confirmed by school administration before launch. The contact numbers are reproduced from the public school blog and may need verification.
No unrelated stock photographs are presented as Magaba school photographs. The gallery links to the school's public source pending permission and delivery of original school images.
The map uses approximate public coordinates (-4.57667, 30.1025); verify the pin with the school before travel.

## Contact form
This is a static site. The contact form opens the visitor's default email client using `mailto:`. For server-side message handling, connect a trusted form service or backend.


## Online photographs
The homepage hero and gallery use photographs published on Magaba Secondary School's public Blogger site. They load from Blogger and require an internet connection. See `IMAGE-SOURCES.md` for source details and limitations.
