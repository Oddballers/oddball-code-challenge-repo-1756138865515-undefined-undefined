# oddball-code-challenge-repo-1756138865515-undefined-undefined

# Coding Challenge

## Problem Description
Welcome to the coding challenge, undefined! In this challenge, you will be building a simple form management application that utilizes React for the front-end and Ruby on Rails for the back-end. This application will allow users to create, read, update, and delete form submissions. Your work will help modernize the form infrastructure and improve user experience. 

You'll need to create a React component that interacts with a RESTful API built with Ruby on Rails to manage form submissions. The application should adhere to basic accessibility standards and utilize a simple JSON schema for form validation.

## Requirements
- Build a React component that displays a form to collect user data (name, email, and message).
- Implement validation for the form fields (ensure that all fields are required).
- Create a Rails API that handles the following endpoints:
  - `POST /submissions` - to create a new submission.
  - `GET /submissions` - to retrieve all submissions.
  - `PATCH /submissions/:id` - to update a submission.
  - `DELETE /submissions/:id` - to delete a submission.
- Ensure that your React component communicates with the Rails API to perform these actions.
- Implement basic error handling for API requests.
- Use Git for version control and ensure your code is well-structured.
- The application must be responsive and accessible (consider WCAG guidelines).

## Technical Specifications
- **Front-end**: React (version 16.8 or higher)
- **Back-end**: Ruby on Rails (version 6 or higher)
- **Database**: SQLite (for simplicity)
- **Form Validation**: Use a JSON schema for validating the form data.
- **Accessibility**: Follow basic accessibility standards (e.g., ensure labels are associated with inputs).
- **Deployment**: You may use a local environment for testing, but ensure that your app can be easily deployed to a cloud platform like Heroku or AWS.

## Evaluation Criteria
- Correctness: Does the application function as specified?
- Code Quality: Is the code clean, well-organized, and easy to read?
- Accessibility: Does the application adhere to basic accessibility standards?
- Responsiveness: Does the application work well on different screen sizes?
- Version Control: Are commits meaningful and well-documented?

## Submission Instructions
1. Fork this repository to your GitHub account.
2. Clone your forked repository to your local machine.
3. Implement the coding challenge according to the specifications provided above.
4. Commit your changes regularly with clear commit messages.
5. Push your changes back to your forked repository.
6. Create a pull request to submit your solution.
7. Include a README file in your submission that outlines your thought process and any challenges faced.

## Starter Code Files

### Frontend: src/App.js
```javascript
import React, { useState, useEffect } from 'react';
import './App.css';

const App = () => {
  const [submissions, setSubmissions] = useState([]);
  const [formData, setFormData] = useState({ name: '', email: '', message: '' });

  useEffect(() => {
    fetch('/submissions')
      .then(response => response.json())
      .then(data => setSubmissions(data));
  }, []);

  const handleChange = (e) => {
    setFormData({ ...formData, [e.target.name]: e.target.value });
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    fetch('/submissions', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(formData)
    })
    .then(response => response.json())
    .then(data => {
      setSubmissions([...submissions, data]);
      setFormData({ name: '', email: '', message: '' });
    });
  };

  return (
    <div className="App">
      <h1>Form Submissions</h1>
      <form onSubmit={handleSubmit}>
        <label>Name:</label>
        <input type="text" name="name" value={formData.name} onChange={handleChange} required />
        <label>Email:</label>
        <input type="email" name="email" value={formData.email} onChange={handleChange} required />
        <label>Message:</label>
        <textarea name="message" value={formData.message} onChange={handleChange} required></textarea>
        <button type="submit">Submit</button>
      </form>
      <ul>
        {submissions.map((submission, index) => (
          <li key={index}>{submission.name}: {submission.message}</li>
        ))}
      </ul>
    </div>
  );
};

export default App;
```

### Backend: app/controllers/submissions_controller.rb
```ruby
class SubmissionsController < ApplicationController
  before_action :set_submission, only: [:show, :update, :destroy]

  def index
    @submissions = Submission.all
    render json: @submissions
  end

  def create
    @submission = Submission.new(submission_params)
    if @submission.save
      render json: @submission, status: :created
    else
      render json: @submission.errors, status: :unprocessable_entity
    end
  end

  def update
    if @submission.update(submission_params)
      render json: @submission
    else
      render json: @submission.errors, status: :unprocessable_entity
    end
  end

  def destroy
    @submission.destroy
    head :no_content
  end

  private

  def set_submission
    @submission = Submission.find(params[:id])
  end

  def submission_params
    params.require(:submission).permit(:name, :email, :message)
  end
end
```

### Backend: app/models/submission.rb
```ruby
class Submission < ApplicationRecord
  validates :name, presence: true
  validates :email, presence: true
  validates :message, presence: true
end
```

### Database Migration: db/migrate/20230315123456_create_submissions.rb
```ruby
class CreateSubmissions < ActiveRecord::Migration[6.0]
  def change
    create_table :submissions do |t|
      t.string :name
      t.string :email
      t.text :message

      t.timestamps
    end
  end
end
```

---

Good luck with your coding challenge, undefined! We look forward to seeing your solution.