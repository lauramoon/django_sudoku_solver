release: python manage.py migrate
web: python manage.py migrate && gunicorn sudoku.wsgi:application --bind 0.0.0.0:$PORT --log-file -