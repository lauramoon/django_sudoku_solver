release: python manage.py migrate
web: gunicorn sudoku.wsgi:application --bind 0.0.0.0:$PORT --log-file -