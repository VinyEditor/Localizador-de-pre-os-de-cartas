# Localizador-de-pre-os-de-cartas
Localizador de preços de cartas

import requests
from bs4 import BeautifulSoup
import json
import smtplib
from email.mime.text import MIMEText
import time

# Configurações
URL_BASE = "https://ligapokemon.com.br/?view=cards&search="
HEADERS = {"User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36"}  # Para evitar bloqueios
ARQUIVO_PRECOS = "precos.json"
EMAIL_REMETENTE = "seuemail@gmail.com"  # Substitua pelo seu e-mail
SENHA_EMAIL = "suasenha"  # Use app password para Gmail
EMAIL_DESTINATARIO = "destinatario@email.com"
LIMITE_QUEDA = 0.9  # Alerta se preço cair abaixo de 90% do anterior

def buscar_precos(carta_nome):
    """Busca preços de uma carta no site."""
    url = URL_BASE + carta_nome.replace(" ", "+")
    response = requests.get(url, headers=HEADERS)
    if response.status_code != 200:
        print(f"Erro ao acessar {url}: {response.status_code}")
        return []
    
    soup = BeautifulSoup(response.text, 'html.parser')
    # Seleciona elementos de preço (ajuste seletor baseado no HTML do site; inspecione com DevTools)
    precos = []
    for item in soup.find_all('span', class_='price'):  # Exemplo: classe 'price' – verifique o HTML real
        try:
            preco = float(item.text.strip().replace('R$', '').replace(',', '.'))
            precos.append(preco)
        except ValueError:
            continue
    return precos

def carregar_precos_anteriores():
    """Carrega preços salvos."""
    try:
        with open(ARQUIVO_PRECOS, 'r') as f:
            return json.load(f)
    except FileNotFoundError:
        return {}

def salvar_precos(precos):
    """Salva preços atuais."""
    with open(ARQUIVO_PRECOS, 'w') as f:
        json.dump(precos, f)

def enviar_alerta(carta, preco_atual, preco_anterior):
    """Envia e-mail de alerta."""
    msg = MIMEText(f"Preço de {carta} caiu! Anterior: R${preco_anterior}, Atual: R${preco_atual}")
    msg['Subject'] = f"Alerta de Queda de Preço: {carta}"
    msg['From'] = EMAIL_REMETENTE
    msg['To'] = EMAIL_DESTINATARIO
    
    server = smtplib.SMTP('smtp.gmail.com', 587)
    server.starttls()
    server.login(EMAIL_REMETENTE, SENHA_EMAIL)
    server.sendmail(EMAIL_REMETENTE, EMAIL_DESTINATARIO, msg.as_string())
    server.quit()
    print(f"Alerta enviado para {carta}")

def monitorar_cartas(cartas):
    """Monitora lista de cartas."""
    precos_anteriores = carregar_precos_anteriores()
    precos_atuais = {}
    
    for carta in cartas:
        precos = buscar_precos(carta)
        if precos:
            preco_min = min(precos)
            precos_atuais[carta] = preco_min
            if carta in precos_anteriores:
                if preco_min < precos_anteriores[carta] * LIMITE_QUEDA:
                    enviar_alerta(carta, preco_min, precos_anteriores[carta])
            print(f"{carta}: Preço mínimo R${preco_min}")
        else:
            print(f"Nenhuma listagem encontrada para {carta}")
        time.sleep(1)  # Pausa para não sobrecarregar o site
    
    salvar_precos(precos_atuais)

# Exemplo de uso: Liste cartas para monitorar
cartas_para_monitorar = ["Charizard", "Pikachu"]  # Substitua por nomes reais
monitorar_cartas(cartas_para_monitorar)
