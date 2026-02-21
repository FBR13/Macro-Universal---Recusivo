# Logitech G Hub - Recoil Control Script 🎯

Este é um script Lua desenvolvido para mouses Logitech (compatível com Logitech G Hub e Logitech Gaming Software). Ele atua como um macro de controle de recuo suave, puxando o ponteiro levemente para baixo enquanto você atira, melhorando a precisão. 

O script foi projetado para ser prático: você ajusta a força do recuo "in-game" sem precisar voltar ao software da Logitech.

---

## 🇧🇷 Sobre o Script

Com este código, você consegue controlar a intensidade do macro sem precisar abrir o Logitech G Hub. Para ajustar, basta ativar a tecla **Scroll Lock** no seu teclado. Com ela ativada, clique no **Botão 5 do mouse** para aumentar a intensidade (+1) ou no **Botão 4** para diminuir (-1). Para ativar o funcionamento do macro, basta deixar o **Caps Lock** ligado. O script independe da marca do seu teclado, funcionando perfeitamente lendo o estado do Windows.

## 🇺🇸 About the Script

With this code, you can control the macro's intensity without having to open the Logitech G Hub. To adjust it, simply turn on the **Scroll Lock** key on your keyboard. While it's on, click **Mouse Button 5** to increase the intensity (+1) or **Mouse Button 4** to decrease it (-1). To activate the macro and control the recoil, just keep **Caps Lock** turned on. The script works independently of your keyboard brand by reading the Windows toggle states directly.

---

## 🎮 Como Usar / How to Use

| Ação / Action | Comando / Command |
| :--- | :--- |
| **Ativar Macro (Recoil ON)** | `Caps Lock` ON |
| **Desativar Macro (Recoil OFF)** | `Caps Lock` OFF |
| **Habilitar Ajuste de Força** | `Scroll Lock` ON |
| **Aumentar Recuo (+1)** | `Scroll Lock` ON + `Mouse Button 5` |
| **Diminuir Recuo (-1)** | `Scroll Lock` ON + `Mouse Button 4` |
| **Atirar com Recuo** | `Botão Direito` + `Botão Esquerdo` (Hold) |

*Nota: A força mínima do recuo é 1 e a máxima é 50.*

---

## ⚙️ Instalação no Logitech G Hub

1. Abra o **Logitech G Hub**.
2. Clique no perfil ativo do seu mouse (Desktop ou o jogo específico).
3. Vá no ícone de **Scripting** (ícone `</>` na parte inferior/superior).
4. Clique em **Criar um novo script Lua** (Create a new Lua script).
5. Apague qualquer código existente na tela.
6. Cole o código do arquivo `script.lua` deste repositório.
7. Clique em **Script > Salvar e Executar** (Save & Run).
8. Você verá a mensagem `"Recoil Script Loaded"` no console inferior, confirmando que está funcionando.

---