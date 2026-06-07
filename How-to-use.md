**Make a validator.js file as middleware**

```bash
import { Validator } from "@arweb/express-validate-rules";
import mysqlConnection from "../connection.js";

const MAX_IMAGE_SIZE = 2000000; // 2MB
const dbConnections = { type: "mysql", client: mysqlConnection };

/*******************************
 CUSTOM RULE
*******************************/

const emptyArray = async (value) => {
	if (!Array.isArray(value)) return false;

	return value.length > 0;
};

// 🔹 Middleware
const validation = async (req, res, next) => {
  const rules = {
    first_name: [
      { validator: "required", message: "First name is required" },
      {
        validator: "string_length",
        options: { length: 3, length_type: "min" },
        message: "First name must be at least 3 chars",
      },
      {
        validator: "string_length",
        options: { length: 15, length_type: "max" },
        message: "First name must be at most 15 chars",
      },
    ],
    last_name: [
      { validator: "required", message: "Last name is required" },
      {
        validator: "string_length",
        options: { length: 3, length_type: "min" },
        message: "Last name must be at least 3 chars",
      },
      {
        validator: "string_length",
        options: { length: 15, length_type: "max" },
        message: "Last name must be at most 15 chars",
      },
    ],
    email: [
      { validator: "required", message: "Email is required" },
      { validator: "email", message: "Email must be valid" },
      {
        validator: "unique",
        options: {
          collection: "student",
          field: "email",
          ...(req.params?.student_id
            ? {
                exclude: {
                  field: "student_id",
                  value: req.params.student_id,
                },
              }
            : {}),
        },
        message: "Email already exists",
      },
    ],
    password: [
      { validator: "required", message: "Password is required" },
      {
        validator: "string_length",
        options: { length: 20, length_type: "max" },
        message: "Maximum : 20 characters allowed",
      },
    ],
     skills: [
		{
		  validator: "empty_array",
		  message: "Required"
		}
	],
    profile_picture: [
      {
        validator: "file_mime",
        options: { types: ["image/jpeg", "image/png"] },
        message: "Only JPG or PNG allowed",
      },
      {
        validator: "file_storage_size",
        options: { size_bytes: MAX_IMAGE_SIZE, size_type: "max" },
        message: "File must be under 2MB",
      },
    ],
  };

  const data = {
    first_name: req.body.first_name,
    last_name: req.body.last_name,
    email: req.body.email,
    profile_picture: req.file,
    password: req.body.password,
  };

  const validator = new Validator(rules, dbConnections);

  validator.addRule("empty_array", emptyArray); // If any custom rules added

  const errors = await validator.validate(data);

  if (errors) {
    return res.status(400).json({
      statusCode: 400,
      message: "Recorrect errors",
      error: errors,
    });
  }

  next();
};

export default validation;


```

***

Use it like 

```bash

import validation from "../shared/middlewares/student_validator.js";

router.post(
  "/",
  uploadStudentProPic.single("profile_picture"),
  validation,
  postStudents
);
```

_**N.B.:**_ Use connection pool
---

Better make two validations file. One for insert and other for update. It will be much better
