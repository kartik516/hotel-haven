from flask import Flask, render_template, request, redirect, url_for, session, flash
from werkzeug.security import generate_password_hash, check_password_hash
from flask_mysqldb import MySQL
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
import MySQLdb.cursors
from flask import Flask, request
from flask_bcrypt import Bcrypt


app = Flask(__name__)
bcrypt = Bcrypt(app)


# MySQL Database URI for SQLAlchemy
app.config['SQLALCHEMY_DATABASE_URI'] = 'mysql://root:Himmishu@8198@localhost/hotel_booking'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False


# Setup the database configuration
app.config['MYSQL_HOST'] = 'localhost'
app.config['MYSQL_USER'] = 'root'  # Replace with your MySQL username
app.config['MYSQL_PASSWORD'] = 'Himmishu@8198'  # Replace with your MySQL password
app.config['MYSQL_DB'] = 'hotel_db'

mysql = MySQL(app)

app.secret_key = 'Himmishu@8198'

# Helper function to get database connection
def get_db_connection():
    connection = mysql.connection
    return connection

# Home Route
@app.route('/')
def home():
    return render_template('index.html')

# Signup for Normal User
@app.route('/signup', methods=['GET', 'POST'])
def signup():
    if request.method == 'POST':
        username = request.form['username']
        email = request.form['email']
        password = request.form['password']
        hashed_password = generate_password_hash(password, method='sha256')

        connection = get_db_connection()
        cursor = connection.cursor()
        cursor.execute('INSERT INTO users (username, email, password, role) VALUES (%s, %s, %s, %s)', 
                       (username, email, hashed_password, 'user'))
        connection.commit()

        cursor.close()
        connection.close()

        flash("Signup successful! Please login.", "success")
        return redirect(url_for('login'))
    return render_template('signup.html')

# Login for Normal User
@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        email = request.form['email']
        password = request.form['password']

        connection = get_db_connection()
        cursor = connection.cursor(MySQLdb.cursors.DictCursor)

        cursor.execute('SELECT * FROM users WHERE email = %s AND role = %s', (email, 'user'))
        user = cursor.fetchone()

        cursor.close()
        connection.close()

        if user and check_password_hash(user['password'], password):
            session['user_id'] = user['id']
            session['username'] = user['username']
            flash("Login successful!", "success")
            return redirect(url_for('user_dashboard'))
        else:
            flash("Invalid credentials, please try again.", "error")
    return render_template('login.html')

# User Dashboard
@app.route('/user_dashboard')
def user_dashboard():
    if 'user_id' not in session:
        flash("Please login first.", "error")
        return redirect(url_for('login'))

    # Fetch user bookings
    connection = get_db_connection()
    cursor = connection.cursor(MySQLdb.cursors.DictCursor)
    cursor.execute('SELECT * FROM bookings WHERE user_id = %s', (session['user_id'],))
    bookings = cursor.fetchall()

    cursor.close()
    connection.close()

    return render_template('user_dashboard.html', bookings=bookings)

# Rooms Availability and Booking for Normal Users
@app.route('/rooms', methods=['GET', 'POST'])
def rooms():
    location = request.args.get('location')
    check_in = request.args.get('check_in')
    check_out = request.args.get('check_out')

    query = 'SELECT * FROM rooms WHERE availability = TRUE'
    filters = []

    if location:
        query += " AND location = %s"
        filters.append(location)
    if check_in and check_out:
        query += " AND id NOT IN (SELECT room_id FROM bookings WHERE (check_in_date BETWEEN %s AND %s OR check_out_date BETWEEN %s AND %s))"
        filters.extend([check_in, check_out, check_in, check_out])

    connection = get_db_connection()
    cursor = connection.cursor(MySQLdb.cursors.DictCursor)
    cursor.execute(query, tuple(filters))
    rooms = cursor.fetchall()

    cursor.close()
    connection.close()

    return render_template('rooms.html', rooms=rooms)

# Book Room for Normal User
@app.route('/book_room/<int:room_id>', methods=['GET', 'POST'])
def book_room(room_id):
    if 'user_id' not in session:
        flash("Please login first.", "error")
        return redirect(url_for('login'))

    if request.method == 'POST':
        check_in = request.form['check_in']
        check_out = request.form['check_out']

        connection = get_db_connection()
        cursor = connection.cursor()
        cursor.execute('INSERT INTO bookings (user_id, room_id, check_in_date, check_out_date, status) VALUES (%s, %s, %s, %s, %s)', 
                       (session['user_id'], room_id, check_in, check_out, 'Booked'))
        connection.commit()

        cursor.close()
        connection.close()

        flash("Room booked successfully!", "success")
        return redirect(url_for('user_dashboard'))

    return render_template('book_room.html', room_id=room_id)

# Staff Login
@app.route('/staff_login', methods=['GET', 'POST'])
def staff_login():
    if request.method == 'POST':
        email = request.form['email']
        password = request.form['password']

        connection = get_db_connection()
        cursor = connection.cursor(MySQLdb.cursors.DictCursor)

        cursor.execute('SELECT * FROM users WHERE email = %s AND role = %s', (email, 'staff'))
        staff = cursor.fetchone()

        cursor.close()
        connection.close()

        if staff and check_password_hash(staff['password'], password):
            session['staff_id'] = staff['id']
            session['staff_username'] = staff['username']
            flash("Login successful!", "success")
            return redirect(url_for('staff_dashboard'))
        else:
            flash("Invalid credentials, please try again.", "error")
    return render_template('staff_login.html')

# Staff Dashboard
@app.route('/staff_dashboard')
def staff_dashboard():
    if 'staff_id' not in session:
        flash("Please login as staff first.", "error")
        return redirect(url_for('staff_login'))

    connection = get_db_connection()
    cursor = connection.cursor(MySQLdb.cursors.DictCursor)

    cursor.execute('SELECT COUNT(*) AS total_rooms FROM rooms')
    total_rooms = cursor.fetchone()['total_rooms']

    cursor.execute('SELECT COUNT(*) AS available_rooms FROM rooms WHERE availability = TRUE')
    available_rooms = cursor.fetchone()['available_rooms']

    cursor.execute('SELECT COUNT(*) AS booked_rooms FROM bookings WHERE status = "Booked"')
    booked_rooms = cursor.fetchone()['booked_rooms']

    cursor.close()
    connection.close()

    return render_template('staff_dashboard.html', total_rooms=total_rooms, available_rooms=available_rooms, booked_rooms=booked_rooms)

# Start the Flask app
if __name__ == '__main__':
    app.run(debug=True)
