import express from "express";
import cors from "cors";
import dotenv from "dotenv";
dotenv.config();
import "./database.js";
import produtosRouter from "./routes/produtos.js";
import pedidosRouter from "./routes/pedidos.js";
import pagamentosRouter from "./routes/pagamentos.js";
import adminRouter from "./routes/admin.js";

const app = express();
app.use(cors({ origin: process.env.FRONTEND_URL }));
app.use(express.json());

app.use("/api/produtos", produtosRouter);
app.use("/api/pedidos", pedidosRouter);
app.use("/api/pagamentos", pagamentosRouter);
app.use("/api/admin", adminRouter);

app.get("/", (req, res) => res.send("Backend rodando!"));

app.listen(4000, () => console.log("Servidor backend rodando na porta 4000"));