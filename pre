📁 โครงสร้างโปรเจค (จำให้ขึ้นใจ)
src/
  app.ts
  routes/
    authRoutes.ts
    itemRoutes.ts
  controllers/
    authController.ts
    itemController.ts
  middleware/
    requireLogin.ts
  services/
    fileDb.ts
  views/
    login.ejs
    list.ejs
------------------------------------------------------------------------

🔥 1. app.ts (ตัวหลัก — ทุกอย่างต้องมี)

import express from "express";
import session from "express-session";
import path from "path";

import authRoutes from "./routes/authRoutes";
import itemRoutes from "./routes/itemRoutes";

const app = express();

// IMPORTANT
app.use(express.urlencoded({ extended: true }));
app.use(express.json());

app.use(session({
  secret: "secret",
  resave: false,
  saveUninitialized: false,
  cookie: { httpOnly: true, sameSite: "lax" }
}));

app.set("view engine", "ejs");
app.set("views", path.join(process.cwd(), "src/views"));

// routes
app.use(authRoutes);
app.use(itemRoutes);

app.listen(3000, () => console.log("http://localhost:3000"));

------------------------------------------------------------------------


🔐 2. middleware/requireLogin.ts

import { Request, Response, NextFunction } from "express";

export function requireLogin(req: Request, res: Response, next: NextFunction) {
  if (!req.session.userId) {
    return res.redirect("/");
  }
  next();
}

------------------------------------------------------------------------


👤 3. controllers/authController.ts

import { Request, Response } from "express";

const users = [
  { id: 1, username: "user1", password: "1234" }
];

export function loginPage(req: Request, res: Response) {
  res.render("login");
}

export function login(req: Request, res: Response) {
  const { username, password } = req.body;

  const user = users.find(u => u.username === username && u.password === password);

  if (!user) return res.redirect("/?err=invalid");

  req.session.userId = user.id;
  req.session.username = user.username;

  res.redirect("/items");
}

export function logout(req: Request, res: Response) {
  req.session.destroy(() => {
    res.redirect("/");
  });
}

------------------------------------------------------------------------


📦 4. controllers/itemController.ts

import { Request, Response } from "express";

let items = ["apple", "banana"];

export function listPage(req: Request, res: Response) {
  res.render("list", { items, username: req.session.username });
}

export function addItem(req: Request, res: Response) {
  const name = (req.body.name ?? "").toString().trim();

  if (name) items.push(name);

  res.redirect("/items");
}

export function deleteItem(req: Request, res: Response) {
  const index = Number(req.body.index);

  if (!isNaN(index)) items.splice(index, 1);

  res.redirect("/items");
}

------------------------------------------------------------------------


🔗 5. routes/authRoutes.ts

import { Router } from "express";
import { loginPage, login, logout } from "../controllers/authController";

const router = Router();

router.get("/", loginPage);
router.post("/login", login);
router.post("/logout", logout);

export default router;

------------------------------------------------------------------------

🔗 6. routes/itemRoutes.ts

import { Router } from "express";
import { listPage, addItem, deleteItem } from "../controllers/itemController";
import { requireLogin } from "../middleware/requireLogin";

const router = Router();

router.get("/items", requireLogin, listPage);
router.post("/add", requireLogin, addItem);
router.post("/delete", requireLogin, deleteItem);

export default router;

------------------------------------------------------------------------

🧾 7. views/login.ejs

<h1>Login</h1>
<form method="POST" action="/login">
  <input name="username" />
  <input name="password" type="password" />
  <button>Login</button>
</form>


------------------------------------------------------------------------


🧾 8. views/list.ejs

<h1>Items</h1>
<p>Hello <%= username %></p>

<form method="POST" action="/add">
  <input name="name" />
  <button>Add</button>
</form>

<ul>
  <% items.forEach((item, i) => { %>
    <li>
      <%= item %>
      <form method="POST" action="/delete">
        <input type="hidden" name="index" value="<%= i %>" />
        <button>Delete</button>
      </form>
    </li>
  <% }) %>
</ul>

<form method="POST" action="/logout">
  <button>Logout</button>
</form>

------------------------------------------------------------------------
⚡ ถ้าเจอ “JWT” (อัปเกรดจาก session)

[ ใน login ]

import jwt from "jsonwebtoken";

const token = jwt.sign({ userId: user.id }, "secret");
res.cookie("token", token);


[ middleware ]

const token = req.cookies.token;
jwt.verify(token, "secret");

------------------------------------------------------------------------
💥 สูตรจำ
🧠 MVC flow
Route → Controller → Service/Data → View

🧠 เวลาทำข้อสอบให้คิดแบบนี้
ถ้าโจทย์บอก:
“login” → ไป authController
“add/delete” → itemController
“protect page” → middleware
“show page” → res.render()

👉 ถ้าคิดไม่ออก:
copy route ก่อน
เขียน controller แบบง่ายๆ
console.log ดูค่า
ค่อย refine
