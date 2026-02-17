# Birthday Wisher

Automatically sends a personalized birthday email to people whose birthday matches today's date.

## How It Works

1. Reads `birthdays.csv` to check if anyone has a birthday today
2. Picks a random letter template from `letter_templates/`
3. Replaces the `[NAME]` and `[SENDER]` placeholders with the person's name and sender's name
4. Sends the email via Gmail SMTP

## Setup

1. Install dependencies:
   ```
   pip install pandas python-dotenv
   ```

2. Create a `.env` file with your Gmail credentials:
   ```
   MY_EMAIL="your_email@gmail.com"
   PASSWORD="your_app_password"
   SENDER_NAME="Your Name"
   ```
   > You need a Gmail [App Password](https://myaccount.google.com/apppasswords) (requires 2FA enabled).

3. Create a `birthdays.csv` file (see `birthdays_example.csv` for the format):
   ```
   name,email,year,month,day
   John,john@example.com,1990,5,12
   ```

4. Run the script:
   ```
   python main.py
   ```
