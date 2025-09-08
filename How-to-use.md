**Make a validator.js file as middleware**

```bash
import { Validator } from "@arweb/express-validator";
import connection from "../connection.js";
import path from "path";
import fs from "fs";
import { fileURLToPath } from "url";

const dbConnection = { type: "mysql", client: connection };

const rules = {
  first_name: [
    { validator: "required", message: "First name is required" },
    { validator: "alpha", message: "First name must only contain letters" },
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
    { validator: "alpha", message: "Last name must only contain letters" },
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
      },
      message: "Email already exists",
    },
  ],
  profile_picture: [
    {
      validator: "file_mime",
      options: { types: ["image/jpeg", "image/png"] },
      message: "Only JPG or PNG allowed",
    },
    {
      validator: "file_storage_size",
      options: { size_bytes: 2 * 1024 * 1024, size_type: "max" }, // ✅ fixed 2MB
      message: "File must be under 2MB",
    },
  ],
};

// 🔹 Middleware
const validation = async (req, res, next) => {
  const data = {
    first_name: req.body.first_name,
    last_name: req.body.last_name,
    email: req.body.email,
    profile_picture: req.file,
  };

  const validator = new Validator(rules, dbConnection, {
    errorStrategy: "all",
  });

//   const validator = new Validator(rules, { type: "mysql", client: connection }, {
    errorStrategy: "all",
  });

  const errors = await validator.validate(data);

  if (errors) {
    return res.status(400).json({ errors });
  }

  next();
};

export default validation;
```

***

Use it like 

```bash

import validateStudentData from "../shared/middlewares/student_validator.js";

router.post(
  "/",
  uploadStudentProPic.single("profile_picture"),
  validateStudentData,
  postStudents
);
```
