# MediCarePlus

MediCarePlus is a Django-based healthcare management project with modules for:

- `accounts` — user authentication and profile management
- `billing` — invoicing, payments, and inventory billing
- `consultations` — doctor consultations and scheduling
- `core` — shared application logic and utilities
- `patients` — patient records and medical history
- `pharmacy` — pharmacy inventory and dispensing
- `prescriptions` — prescription creation and management

## Project setup

1. Clone this repository:
   ```powershell
   git clone https://github.com/laxit-sankhat/ITHACKS.git
   cd ITHACKS
   ```

2. Create and activate a Python virtual environment:
   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

3. Install dependencies:
   ```powershell
   pip install -r requirements.txt
   ```

4. Configure environment variables and database settings:
   - If a `.env.example` file exists, copy it to `.env`.
   - Update database settings in `config/settings.py` if needed.

5. Apply migrations:
   ```powershell
   python manage.py makemigrations
   python manage.py migrate
   ```

6. Create a superuser:
   ```powershell
   python manage.py createsuperuser
   ```

7. Start the development server:
   ```powershell
   python manage.py runserver
   ```

8. Open the site in a browser:
   ```text
   http://127.0.0.1:8000/
   ```

## Notes

- If `requirements.txt` is missing, install Django and other dependencies manually.
- The settings module is located under `config/`.
- Use the Django admin site to manage users and application data.

## Contact

Maintained by `laxit-sankhat`.
