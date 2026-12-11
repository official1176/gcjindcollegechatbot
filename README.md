# Government P.G. College, Jind — Student Helpdesk

The redesigned site uses the college crest and campus photos supplied for this
project. It includes a rotating photo banner, a futuristic college dashboard,
eight student-helpdesk topics, the College Brain assistant, and a validated
enquiry form. The assistant has a grounded local knowledge mode and optional
server-side generative AI mode.

## Open the final site

Open `index.html` in a browser. The file contains the page styles and JavaScript;
keep the accompanying `static/images` folder beside it so the college logo and
photos load. The standalone chat works without a Python server.

## Optional Flask mode

1. Install Python 3.10 or later.
2. From this folder, install Flask:

   ```powershell
   python -m pip install -r requirements.txt
   ```

3. Start the app:

   ```powershell
   python app.py
   ```

4. Open <http://127.0.0.1:5000>.

## College details and helpdesk

- Phone: 01681-249580
- Email: gc_jind@yahoo.co.in
- Address: Gohana Road, Housing Board Colony, Shiv Colony, Jind, Haryana 126102
- Helpdesk topics: admissions, courses/departments, fees/scholarships, exams/results,
  certificates/documents, faculty, campus/student life, and general office contact.

The programme list, fees, scholarship deadlines, faculty directory, and office
hours are not guessed. The site directs students to the college office for current
information. Enquiry forms validate locally and do not forward or store personal data.

## Optional generative AI

The Flask app uses grounded College Brain responses when an OpenAI API key is set
on the server. Set these environment variables in PowerShell before starting the
app (never put the key in HTML or JavaScript):

```powershell
$env:OPENAI_API_KEY = "your-api-key"
$env:COLLEGE_AI_MODEL = "gpt-5.4-mini"
python app.py
```

Without a key, the site uses its local college knowledge guide. Both modes avoid
guessing current fees, course availability, admission dates, or staff details.
Generative mode requires an OpenAI API account and may incur usage charges.
