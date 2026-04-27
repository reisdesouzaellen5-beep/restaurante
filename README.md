body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #0f2027, #2c5364);
  color: white;
  text-align: center;
}

header {
  padding: 20px;
}

.hero {
  margin-top: 50px;
}

.btn-animado {
  padding: 15px 30px;
  font-size: 18px;
  border: none;
  border-radius: 30px;
  background: #00ffcc;
  color: black;
  cursor: pointer;
  transition: 0.3s;
  animation: pulse 1.5s infinite;
}

.btn-animado:hover {
  transform: scale(1.1);
  background: #00cc99;
}

/* ANIMAÇÃO */
@keyframes pulse {
  0% {
    box-shadow: 0 0 0 0 rgba(0,255,204,0.7);
  }
  70% {
    box-shadow: 0 0 0 20px rgba(0,255,204,0);
  }
  100% {
    box-shadow: 0 0 0 0 rgba(0,255,204,0);
  }
}

.cardapio {
  margin-top: 50px;
}

.item {
  background: rgba(255,255,255,0.1);
  margin: 10px auto;
  padding: 15px;
  width: 200px;
  border-radius: 10px;
}
