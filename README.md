# ⚔️ Soldados vs Brairots

Um jogo de defesa tower-defense inspirado em Plants vs Zombies, mas com **Soldados defensivos** e **Brairots inimigos**.

## 🎮 Mecânica do Jogo

### Objetivo
Capturar **20 Brairots** e colocá-los na base para vencer!

### Como Jogar

1. **Defenda a Bridge (Ponte)**
   - Coloque **Soldados** e **Veículos** no grid 4x4
   - Eles atacarão automaticamente os Brairots que saem da ponte

2. **Matando Inimigos**
   - Quando mata um Brairot → vai pro **INVENTÁRIO**
   - No inventário você pode:
     - **💰 VENDER**: Ganha moedas (20% do custo do soldado)
     - **📤 COLOCAR NA BASE**: Conta para o objetivo

3. **Sistema de Moedas**
   - Comece com **300 moedas**
   - Gaste para colocar:
     - 🪖 **Soldado**: 100 moedas (1 quadradinho)
     - 🚗 **Veículo**: 300 moedas (2x2 quadradinhos)

4. **Ondas**
   - Ondas progressivas de inimigos
   - Cada onda mais difícil que a anterior

5. **Vidas**
   - Você começa com **5 vidas**
   - Cada Brairot que chega à base custa 1 vida
   - Game Over = 0 vidas

## 🛠️ Instalação

### Requisitos
- Python 3.8+

### Passo 1: Clone o repositório
```bash
git clone https://github.com/NEVESSGzzy/soldados-vs-brairots.git
cd soldados-vs-brairots
```

### Passo 2: Instale as dependências
```bash
pip install -r requirements.txt
```

### Passo 3: Execute o jogo
```bash
python main.py
```

## 🎮 Controles

| Ação | Controle |
|------|----------|
| **Selecionar Soldado** | Clique no botão ou tecla `1` |
| **Selecionar Veículo** | Clique no botão ou tecla `2` |
| **Colocar Unidade** | Clique na célula desejada no grid |
| **Vender Brairot** | Clique em "VENDER" no inventário |
| **Colocar na Base** | Clique em "BASE" no inventário |

## 🎯 Unidades

### Soldados (🪖)
- **Custo**: 100 moedas
- **Tamanho**: 1 quadradinho
- **Dano**: 20
- **Alcance**: 200px
- **Velocidade de Tiro**: Normal

### Veículos (🚗)
- **Custo**: 300 moedas
- **Tamanho**: 2x2 quadradinhos
- **Dano**: 50
- **Alcance**: 250px
- **Velocidade de Tiro**: Mais lento

## 👹 Inimigos

### Brairots
- **Vida**: 30
- **Velocidade**: Rápida
- **Dano**: 10 vidas quando chega à base
- **Valor**: Vale 1 captura para o objetivo

### Veículos Inimigos
- **Vida**: 100
- **Velocidade**: Lenta
- **Dano**: 20 vidas quando chega à base
- **Valor**: Vale 1 captura para o objetivo

## 🏆 Vitória

Coloque **20 Brairots** na base = **VITÓRIA!**

## 📁 Estrutura do Projeto

```
soldados-vs-brairots/
├── main.py                 # Ponto de entrada do jogo
├── config.py              # Configurações do jogo
├── requirements.txt       # Dependências
├── src/
│   ├── game.py           # Lógica principal do jogo
│   ├── unidades.py       # Classes: Soldado e Veículo
│   ├── inimigos.py       # Classes: Brairot e VeiculoInimigo
│   ├── grade.py          # Sistema de grid 4x4
│   └── inventario.py     # Sistema de inventário
└── README.md
```

## 🚀 Features

✅ Grid tático 4x4  
✅ 2 tipos de unidades (Soldado e Veículo)  
✅ Sistema de inventário  
✅ Vender e colocar na base  
✅ Ondas progressivas  
✅ Sistema de moedas  
✅ Mecânica de vida  
✅ Score e progresso visual  

## 🐛 Bugs Conhecidos

Nenhum por enquanto! 🎉

## 🔮 Próximas Features

- [ ] Efeitos sonoros
- [ ] Animações melhoradas
- [ ] Mais tipos de unidades
- [ ] Modo infinito
- [ ] Sistema de upgrades
- [ ] Leaderboard
- [ ] Menu principal

## 📝 Licença

MIT License - Sinta-se livre para usar, modificar e compartilhar!

## 👨‍💻 Autor

Criado com ❤️ por **NEVESSGzzy**

---

**Divirta-se defendendo a ponte!** 🎮⚔️
