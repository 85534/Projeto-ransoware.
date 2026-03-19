# Projeto-ransoware keyloger.
Reflexão de projeto open source 


🔐 O que é Ransomware
Ransomware é um tipo de malware que:
Criptografa seus arquivos ou bloqueia o sistema
Exige pagamento (resgate) para liberar o acesso �
Surfshark
🧠 Como funciona (estrutura real)
Um ransomware típico tem:
Infeção inicial
phishing (email falso)
download falso
Execução silenciosa
Criptografia de arquivos
Exibição da nota de resgate
(às vezes) envio de dados roubados
🧨 Exemplos reais
CryptoLocker
WannaCry
Locky
Ryuk
👉 Esses atacam empresas, hospitais, etc.
⌨️ O que é Keylogger
Keylogger é um malware que:
Registra tudo que você digita (senhas, chats, etc.) �
Surfshark
🧠 Como funciona
Ele roda em segundo plano e pode:
capturar teclado
tirar prints
registrar cliques
enviar dados para o atacante �
SOC Prime
⚠️ Diferença importante
Ransomware → sequestra dados
Keylogger → espiona e rouba informações
Muita gente confunde, mas são coisas diferentes �
Consulpam Consultoria
🧪 Exemplo educacional (SIMPLIFICADO, NÃO MALICIOSO)
🔹 Simulação de Keylogger (educacional)
Python
# Exemplo educativo - captura teclas localmente (sem envio)
from pynput import keyboard

def on_press(key):
    try:
        print(f'Tecla: {key.char}')
    except:
        print(f'Tecla especial: {key}')

with keyboard.Listener(on_press=on_press) as listener:
    listener.join()
👉 Isso é apenas para estudo local (não envia dados)
🔹 Simulação de "ransomware" (seguro)
Python
# SIMULAÇÃO - não criptografa nada real
print("Seus arquivos foram bloqueados (simulação)")
👉 Ransomware real usa criptografia forte (AES/RSA)
🧠 Como estudar isso do jeito certo (ético)
Se você quer aprender de verdade (recomendado 👇):
✔️ Áreas seguras
Segurança da informação
Pentest (ethical hacking)
Malware analysis
✔️ Ferramentas legais
Kali Linux
Wireshark
Metasploit
ambientes isolados (VM)
🛡️ Como se proteger
Não clicar em links suspeitos
Usar antivírus
Ativar 2FA
Manter sistema atualizado �
Tecnoblog

