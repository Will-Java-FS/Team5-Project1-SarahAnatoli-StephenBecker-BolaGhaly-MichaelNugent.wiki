# 1. **Users**
This table stores user information, including authentication and profile details.

- **Table Name:** `users`
- **Fields:**
  - `id` (Primary Key, Auto Increment)
  - `username` (Unique, Not Null)
  - `email` (Unique, Not Null)
  - `password_hash` (Not Null)
  - `first_name`
  - `last_name`
  - `age`
  - `weight`
  - `height`
  - `gender`
  - `created_at` (Timestamp)
  - `updated_at` (Timestamp)
  - `role` (Default: 'user', for differentiating users and admins)

# 2. **UserProfiles**
This table stores additional profile information, such as dietary preferences and goals.

- **Table Name:** `user_profiles`
- **Fields:**
  - `user_id` (Primary Key, Foreign Key references `users(id)`)
  - `profile_picture` (URL or Binary Data)
  - `daily_calorie_goal`
  - `created_at` (Timestamp)
  - `updated_at` (Timestamp)

# 3. **FoodItems**
This table stores information about different food items and their caloric content.

- **Table Name:** `food_items`
- **Fields:**
  - `id` (Primary Key, Auto Increment)
  - `name` (Not Null)
  - `calories` (Not Null)
  - `serving_size`
  - `protein`
  - `carbs`
  - `fat`
  - `created_at` (Timestamp)
  - `updated_at` (Timestamp)

# 4. **UserFoodLogs**
This table records the food items logged by users along with the date and time of consumption.

- **Table Name:** `user_food_logs`
- **Fields:**
  - `id` (Primary Key, Auto Increment)
  - `user_id` (Foreign Key references `users(id)`)
  - `food_item_id` (Foreign Key references `food_items(id)`)
  - `quantity` (Number of servings)
  - `calories` (Calculated based on `quantity` and `food_items.calories`)
  - `log_date` (Date of consumption)
  - `created_at` (Timestamp)
  - `updated_at` (Timestamp)

# 5. **BMIRecords**
This table stores the BMI records of users over time.

- **Table Name:** `bmi_records`
- **Fields:**
  - `id` (Primary Key, Auto Increment)
  - `user_id` (Foreign Key references `users(id)`)
  - `bmi_value` (Calculated based on `weight` and `height`)
  - `recorded_at` (Timestamp)

# 6. **Exercises**
This table stores different exercises and the estimated calories burned per unit of time.

- **Table Name:** `exercises`
- **Fields:**
  - `id` (Primary Key, Auto Increment)
  - `name` (Not Null)
  - `calories_burned_per_minute` (Not Null)
  - `created_at` (Timestamp)
  - `updated_at` (Timestamp)

# 7. **UserExerciseLogs**
This table records the exercises logged by users along with the date, time, and duration.

- **Table Name:** `user_exercise_logs`
- **Fields:**
  - `id` (Primary Key, Auto Increment)
  - `user_id` (Foreign Key references `users(id)`)
  - `exercise_id` (Foreign Key references `exercises(id)`)
  - `duration_minutes` (Duration of the exercise in minutes)
  - `calories_burned` (Calculated based on `duration_minutes` and `exercises.calories_burned_per_minute`)
  - `log_date` (Date of exercise)
  - `created_at` (Timestamp)
  - `updated_at` (Timestamp)

# 8. **AdminActions**
This table logs actions performed by admins for auditing purposes.

- **Table Name:** `admin_actions`
- **Fields:**
  - `id` (Primary Key, Auto Increment)
  - `admin_id` (Foreign Key references `users(id)`)
  - `action` (Description of the action performed)
  - `target_user_id` (Optional, Foreign Key references `users(id)`, if the action targets a specific user)
  - `created_at` (Timestamp)

# Relationships Between Tables

- **`users` and `user_profiles`:** One-to-One relationship. Each user has one profile.
- **`users` and `user_food_logs`:** One-to-Many relationship. Each user can have multiple food logs.
- **`food_items` and `user_food_logs`:** One-to-Many relationship. Each food item can be logged by multiple users.
- **`users` and `bmi_records`:** One-to-Many relationship. Each user can have multiple BMI records.
- **`users` and `user_exercise_logs`:** One-to-Many relationship. Each user can have multiple exercise logs.
- **`exercises` and `user_exercise_logs`:** One-to-Many relationship. Each exercise can be logged by multiple users.
- **`users` and `admin_actions`:** One-to-Many relationship. Each admin can perform multiple actions.

# Additional Considerations

- **Indexes:** Add indexes on frequently queried fields such as `email` in `users`, `user_id` in `user_food_logs`, and `log_date` in `user_food_logs` and `user_exercise_logs`.
- **Constraints:** Ensure referential integrity with foreign key constraints to maintain consistent and accurate data.
- **Data Privacy:** Implement appropriate security measures to protect sensitive user information, especially in `users` and `user_profiles` tables.

# Example SQL Schema

Here's an example of how the SQL schema might look:

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(255) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(255),
    last_name VARCHAR(255),
    age INT,
    weight DECIMAL,
    height DECIMAL,
    gender VARCHAR(10),
    role VARCHAR(50) DEFAULT 'user',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE user_profiles (
    user_id INT PRIMARY KEY,
    profile_picture TEXT,
    daily_calorie_goal INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE food_items (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    calories INT NOT NULL,
    serving_size VARCHAR(255),
    protein DECIMAL,
    carbs DECIMAL,
    fat DECIMAL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE user_food_logs (
    id SERIAL PRIMARY KEY,
    user_id INT,
    food_item_id INT,
    quantity DECIMAL,
    calories INT,
    log_date DATE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (food_item_id) REFERENCES food_items(id)
);

CREATE TABLE bmi_records (
    id SERIAL PRIMARY KEY,
    user_id INT,
    bmi_value DECIMAL,
    recorded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE exercises (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    calories_burned_per_minute DECIMAL NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE user_exercise_logs (
    id SERIAL PRIMARY KEY,
    user_id INT,
    exercise_id INT,
    duration_minutes DECIMAL,
    calories_burned DECIMAL,
    log_date DATE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (exercise_id) REFERENCES exercises(id)
);

CREATE TABLE admin_actions (
    id SERIAL PRIMARY KEY,
    admin_id INT,
    action TEXT NOT NULL,
    target_user_id INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (admin_id) REFERENCES users(id),
    FOREIGN KEY (target_user_id) REFERENCES users(id)
);
```

This schema provides a comprehensive foundation for the features described in the user stories and can be expanded as the application grows.