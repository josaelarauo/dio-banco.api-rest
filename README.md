from flask import Flask, request, jsonify
from flask_jwt_extended import (
    JWTManager, create_access_token, jwt_required, get_jwt_identity
)
from datetime import timedelta

app = Flask(_name_)

# Configuração JWT
app.config["JWT_SECRET_KEY"] = "segredo_super_secreto"
app.config["JWT_ACCESS_TOKEN_EXPIRES"] = timedelta(hours=1)

jwt = JWTManager(app)

# "Banco de dados" em memória
usuarios = []
transacoes = []

# ------------------------
# Cadastro de usuário
# ------------------------
@app.route("/register", methods=["POST"])
def register():
    data = request.json

    usuario = {
        "id": len(usuarios) + 1,
        "username": data["username"],
        "password": data["password"]
    }

    usuarios.append(usuario)

    return jsonify({"msg": "Usuário criado com sucesso"}), 201

# ------------------------
# Login (gera JWT)
# ------------------------
@app.route("/login", methods=["POST"])
def login():
    data = request.json

    for user in usuarios:
        if user["username"] == data["username"] and user["password"] == data["password"]:
            token = create_access_token(identity=user["id"])
            return jsonify(access_token=token)

    return jsonify({"msg": "Credenciais inválidas"}), 401

# ------------------------
# Criar transação
# ------------------------
@app.route("/transacoes", methods=["POST"])
@jwt_required()
def criar_transacao():
    user_id = get_jwt_identity()
    data = request.json

    transacao = {
        "id": len(transacoes) + 1,
        "user_id": user_id,
        "tipo": data["tipo"],  # "entrada" ou "saida"
        "valor": data["valor"],
        "descricao": data.get("descricao", "")
    }

    transacoes.append(transacao)

    return jsonify({"msg": "Transação criada", "transacao": transacao}), 201

# ------------------------
# Extrato
# ------------------------
@app.route("/extrato", methods=["GET"])
@jwt_required()
def extrato():
    user_id = get_jwt_identity()

    extrato_usuario = [t for t in transacoes if t["user_id"] == user_id]

    saldo = 0
    for t in extrato_usuario:
        if t["tipo"] == "entrada":
            saldo += t["valor"]
        else:
            saldo -= t["valor"]

    return jsonify({
        "transacoes": extrato_usuario,
        "saldo": saldo
    })

# ------------------------
# Rodar API
# ------------------------
if _name_ == "_main_":
    app.run(debug=True)
