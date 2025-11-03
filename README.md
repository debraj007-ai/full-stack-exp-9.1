
const express = require("express");
const app = express();

// Server port
const PORT = 3000;
const loggerMiddleware = (req, res, next) => {
  const timestamp = new Date().toISOString();
  console.log(`[${timestamp}] ${req.method} ${req.originalUrl}`);
  next(); // Continue to next middleware or route
};

// Apply logging middleware globally to all routes
app.use(loggerMiddleware);

const authMiddleware = (req, res, next) => {
  const authHeader = req.headers["authorization"];

  // Check if Authorization header exists
  if (!authHeader) {
    return res.status(401).json({ error: "Authorization header missing" });
  }

  // Extract token from "Bearer mysecrettoken"
  const token = authHeader.split(" ")[1];

  // Check if token matches expected value
  if (token !== "mysecrettoken") {
    return res.status(403).json({ error: "Invalid or missing token" });
  }

  // Token is valid — continue to the protected route
  next();
};

// Public Route — accessible without authentication
app.get("/public", (req, res) => {
  res.json({ message: "This is a public endpoint, no token needed." });
});

// Protected Route — requires valid Bearer token
app.get("/protected", authMiddleware, (req, res) => {
  res.json({ message: "Access granted! You have a valid token." });
});

app.listen(PORT, () => {
  console.log(` Server running at http://localhost:${PORT}`);
});
