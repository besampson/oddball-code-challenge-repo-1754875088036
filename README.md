# oddball-code-challenge-repo-1754875088036

# Coding Challenge

## Problem Description

Wilcore is building a form-driven user interface for VA.gov that dynamically renders forms based on JSON Schemas and supports secure submission workflows. Your task is to create a simplified dynamic form renderer in React that can:

- Render form fields based on a given JSON Schema.
- Validate user input according to the schema rules.
- Manage form state and submission.
- Provide accessible, reusable components following best practices.
- Implement a backend API endpoint in Ruby on Rails that accepts form submissions and returns validation results.

This challenge simulates a core part of the work you would do on VA.gov with schema-based forms and secure APIs.

---

## Requirements

### Frontend (React)

- Build a React application that renders a form dynamically based on a provided JSON Schema.
- Support the following input types: string, number, boolean.
- Support required fields and simple validation (e.g., minLength, maxLength for strings; minimum, maximum for numbers).
- Display validation errors inline next to the fields.
- Ensure the form is keyboard accessible and follows basic 508 accessibility standards (proper labels, focus management).
- The form should have a "Submit" button that sends the data to the backend API.
- Use functional components and hooks.
- You may use any open-source library for JSON Schema parsing/rendering **except** full form libraries like react-jsonschema-form — the goal is to implement core logic yourself.

### Backend (Ruby on Rails)

- Implement a Rails API endpoint (POST `/api/forms/submit`) which:
  - Accepts JSON payload representing form data.
  - Validates the data against the same JSON Schema used on the frontend.
  - Returns JSON with validation errors if present, or success confirmation.
- Use strong parameter validation and secure coding practices.
- No need for database persistence; focus on validation and response.

---

## Technical Specifications

### JSON Schema Example

```json
{
  "title": "Veteran Information",
  "type": "object",
  "required": ["fullName", "age", "isVeteran"],
  "properties": {
    "fullName": {
      "type": "string",
      "minLength": 3,
      "maxLength": 50
    },
    "age": {
      "type": "number",
      "minimum": 18,
      "maximum": 120
    },
    "isVeteran": {
      "type": "boolean"
    }
  }
}
```

- Your React form should render inputs for `fullName`, `age`, and `isVeteran`.
- Your Rails API should validate incoming form data against this schema.

### Frontend Details

- Use React 16+.
- You may use `fetch` or any HTTP library to communicate with the backend.
- Provide clear error messages for validation failures.
- The UI should be usable on keyboard-only navigation.
- Styling is not the focus but the form should be readable and well-structured.

### Backend Details

- Use Rails 5+ API mode.
- You may use gems for JSON Schema validation (e.g., `json-schema` gem).
- Return HTTP 400 with error details if validation fails.
- Return HTTP 200 with success message if validation passes.

---

## Evaluation Criteria

- **Correctness:** The form dynamically renders from the schema and correctly validates input on both frontend and backend.
- **Code Quality:** Clear, maintainable, and idiomatic React and Ruby code.
- **Accessibility:** The form is accessible (labels, keyboard navigation, error announcements).
- **Security:** Proper handling of input on backend, no security vulnerabilities.
- **Testing:** Basic tests demonstrating validation correctness (optional but a plus).
- **Documentation:** Clear instructions on how to run and test your solution.

---

## Submission Instructions

- Submit a GitHub repository with two folders: `/frontend` (React app) and `/backend` (Rails API).
- Include a README with setup and run instructions.
- Provide sample curl commands or Postman collection to test the backend API.
- Make sure your code is committed and pushed before the deadline.
- Zip the repository or provide a link to the public GitHub repo.

---

Good luck! We look forward to seeing how you approach dynamic form rendering, validation, accessibility, and API design in this challenge.