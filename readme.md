## Part 1. ERD design

https://drawsql.app/teams/md-shahidul-islam/diagrams/eventhive

# Create table and insert data into the table

      # Create users  table
      CREATE TABLE users (
      id SERIAL PRIMARY KEY,
      name VARCHAR(100) NOT NULL,
      email VARCHAR(100) UNIQUE NOT NULL,
      password VARCHAR(100) NOT NULL,
      role VARCHAR(20) NOT NULL DEFAULT 'attendee' CHECK (
            role IN ('attendee', 'organizer')
      ),
      created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
      updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
      );

      select * from users

      # Create events  table
      CREATE TABLE events (
      id SERIAL PRIMARY KEY,
      title VARCHAR(100) NOT NULL,
      description TEXT NOT NULL,
      category VARCHAR(100) NOT NULL,
      date TIMESTAMP NOT NULL,
      location VARCHAR(255) NOT NULL,
      total_seats INT NOT NULL CHECK (total_seats > 0),
      available_seats INT NOT NULL CHECK (
            available_seats BETWEEN 0 AND total_seats
      ),
      price DECIMAL(10, 2) CHECK (price >= 0),
      origanizer_id INT NOT NULL REFERENCES users (id),
      created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
      updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
      )

      # Create bookings table
      CREATE TABLE bookings (
      id SERIAL PRIMARY KEY,
      event_id INT NOT NULL REFERENCES events (id),
      attendee_id INT NOT NULL REFERENCES users (id),
      tickets_booked INT NOT NULL CHECK (tickets_booked >= 1),
      total_price DECIMAL(10, 2) NOT NULL CHECK (total_price >= 0),
      status VARCHAR(20) NOT NULL DEFAULT 'confirmed' CHECK (
            status IN ('confirmed', 'cancelled')
      ),
      created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
      updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
      );

      # Insert data into users table
      INSERT INTO
      users (name, email, password, role)
      VALUES (
            'Shahidul Islam',
            'shahidul@gmail.com',
            'hashed_pass_01',
            'organizer'
      ),
      (
            'Mamun Ahmed',
            'mamun@gmail.com',
            'hashed_pass_02',
            'organizer'
      ),
      (
            'Imran Hossain',
            'imran@gmail.com',
            'hashed_pass_03',
            'attendee'
      ),
      (
            'Liton Mia',
            'liton@gmail.com',
            'hashed_pass_04',
            'attendee'
      ),
      (
            'Rahim Uddin',
            'rahim@gmail.com',
            'hashed_pass_05',
            'attendee'
      ),
      (
            'Karim Hasan',
            'karim@gmail.com',
            'hashed_pass_06',
            'attendee'
      ),
      (
            'Sakib Khan',
            'sakib@gmail.com',
            'hashed_pass_07',
            'attendee'
      ),
      (
            'Nusrat Jahan',
            'nusrat@gmail.com',
            'hashed_pass_08',
            'attendee'
      ),
      (
            'Fatima Akter',
            'fatima@gmail.com',
            'hashed_pass_09',
            'attendee'
      ),
      (
            'Tanvir Ahmed',
            'tanvir@gmail.com',
            'hashed_pass_10',
            'attendee'
      );

      # insert data into events table

      INSERT INTO
      events (
            title,
            description,
            category,
            date,
            location,
            total_seats,
            available_seats,
            price,
            origanizer_id
      )
      VALUES (
            'Web Development Workshop',
            'Learn modern web development with React and Node.js.',
            'Technology',
            '2027-01-10 10:00:00',
            'Dhaka, Bangladesh',
            100,
            100,
            1500.00,
            1
      ),
      (
            'Digital Marketing Seminar',
            'Learn SEO, social media marketing and digital strategies.',
            'Marketing',
            '2027-01-15 11:00:00',
            'Chattogram, Bangladesh',
            80,
            80,
            1000.00,
            2
      ),
      (
            'Database Design Workshop',
            'Learn PostgreSQL database design and SQL queries.',
            'Technology',
            '2027-01-20 09:00:00',
            'Jashore, Bangladesh',
            50,
            50,
            1200.00,
            1
      ),
      (
            'Business Startup Conference',
            'Explore entrepreneurship and startup business opportunities.',
            'Business',
            '2027-01-25 10:00:00',
            'Dhaka, Bangladesh',
            200,
            200,
            2500.00,
            2
      ),
      (
            'Photography Exhibition',
            'A creative photography exhibition for professionals and beginners.',
            'Arts',
            '2027-02-01 15:00:00',
            'Khulna, Bangladesh',
            60,
            60,
            500.00,
            1
      ),
      (
            'Career Development Seminar',
            'Prepare for software engineering and professional careers.',
            'Education',
            '2027-02-05 10:00:00',
            'Jashore, Bangladesh',
            100,
            100,
            800.00,
            2
      ),
      (
            'AI and Machine Learning Conference',
            'Discover modern AI and machine learning technologies.',
            'Technology',
            '2027-02-10 09:00:00',
            'Dhaka, Bangladesh',
            150,
            150,
            3000.00,
            1
      ),
      (
            'Freelancing Training',
            'Learn practical freelancing skills and online earning strategies.',
            'Training',
            '2027-02-15 10:00:00',
            'Rajshahi, Bangladesh',
            75,
            75,
            1000.00,
            2
      ),
      (
            'Financial Management Workshop',
            'Learn business finance and financial planning.',
            'Finance',
            '2027-02-20 11:00:00',
            'Dhaka, Bangladesh',
            90,
            90,
            1800.00,
            1
      ),
      (
            'Cyber Security Awareness',
            'Understand cybersecurity risks and protection strategies.',
            'Technology',
            '2027-02-25 10:00:00',
            'Chattogram, Bangladesh',
            120,
            120,
            2000.00,
            2
      );

      select *
      from events
      # insert data into bookings table

      INSERT INTO
      bookings (
            event_id,
            attendee_id,
            tickets_booked,
            total_price,
            status
      )
      VALUES (1, 3, 2, 3000.00, 'confirmed'),
      (1, 4, 1, 1500.00, 'confirmed'),
      (2, 5, 3, 3000.00, 'confirmed'),
      (3, 6, 2, 2400.00, 'confirmed'),
      (4, 7, 1, 2500.00, 'confirmed'),
      (5, 8, 2, 1000.00, 'cancelled'),
      (6, 9, 1, 800.00, 'confirmed'),
      (
            7,
            10,
            2,
            6000.00,
            'confirmed'
      ),
      (8, 3, 4, 4000.00, 'confirmed'),
      (9, 4, 1, 1800.00, 'cancelled');

## Part 2· SQL queries

      ## Query 1· Booking history

      select
      b.id as booking_id,
      u.name as attendee_name,
      e.id as event_id,
      e.title as event_title,
      b.tickets_booked,
      b.total_price,
      b.status
      from
      bookings b
      inner join users u on b.attendee_id = u.id
      inner join events e on b.event_id = e.id
      order by b.id asc

      ## Query 2· Events with no booking history

      select e.id as event_id, e.title, e.category
      from events e
      where
      not exists (
            select 1
            from bookings b
            where
                  b.event_id = e.id
      )
      order by e.id asc

      ## Query 3· Available tech events

      select
      id as event_id,
      title,
      available_seats,
      price
      from events
      where
      category = 'Technology'
      and available_seats > 0
      and date >= '2027-02-01 09:00:00+06'
