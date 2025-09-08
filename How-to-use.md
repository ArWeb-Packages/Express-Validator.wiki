**Make a validator.js file as middleware**

```bash
import { Validator } from "@arweb/express-validate-rules";
import mysqlConnection from "../connection.js";
import path from "path";
import fs from "fs";

const MAX_IMAGE_SIZE = 2000000; // 2MB
const dbConnections = { type: "mysql", client: mysqlConnection };

// 🔹 Function to build rules dynamically
const getRules = (req) => ({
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
});

// 🔹 Middleware
const validation = async (req, res, next) => {
  const rules = getRules(req); // build rules dynamically here

  const data = {
    first_name: req.body.first_name,
    last_name: req.body.last_name,
    email: req.body.email,
    profile_picture: req.file,
  };

  const validator = new Validator(rules, dbConnections, {
    errorStrategy: "all",
  });

  const errors = await validator.validate(data);
  if (errors) {
    return res.status(400).json({ errors });
  }

  const file = req.file;
  if (file) {
    try {
      const uploadDir = path.join("public", "uploads", "student");
      if (!fs.existsSync(uploadDir)) {
        fs.mkdirSync(uploadDir, { recursive: true });
      }

      const extension = path.extname(file.originalname);
      const trimmedFirstName = req.body.first_name.trim().replace(/\s+/g, "_");
      const filename = `${trimmedFirstName}${extension}`;
      const filepath = path.join(uploadDir, filename);

      await fs.promises.writeFile(filepath, file.buffer);
      req.savedFileName = filename;
    } catch (err) {
      return res.status(500).json({
        statusCode: 500,
        message: "Server error during file saving",
      });
    }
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
