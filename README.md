import pygame
import random

# Inicializa o Pygame
pygame.init()

# Definir as dimensões da tela
largura_tela = 600
altura_tela = 400
tela = pygame.display.set_mode((largura_tela, altura_tela))

# Definir cores
preto = (0, 0, 0)
branco = (255, 255, 255)
vermelho = (255, 0, 0)

# Definir o relógio (FPS)
clock = pygame.time.Clock()

# Definir o jogador
tamanho_jogador = 50
x_jogador = largura_tela // 2
y_jogador = altura_tela - 60
velocidade_jogador = 5

# Definir o item a ser coletado
tamanho_item = 30
x_item = random.randint(0, largura_tela - tamanho_item)
y_item = random.randint(0, altura_tela - tamanho_item)

# Pontuação
pontuacao = 0
font = pygame.font.SysFont(None, 35)

# Função para desenhar o jogador
def desenha_jogador(x, y):
    pygame.draw.rect(tela, branco, [x, y, tamanho_jogador, tamanho_jogador])

# Função para desenhar o item
def desenha_item(x, y):
    pygame.draw.rect(tela, vermelho, [x, y, tamanho_item, tamanho_item])

# Função para mostrar a pontuação
def mostra_pontuacao(pontuacao):
    texto = font.render(f'Pontos: {pontuacao}', True, branco)
    tela.blit(texto, [10, 10])

# Função principal do jogo
def jogo():
    global x_jogador, y_jogador, x_item, y_item, pontuacao

    # Loop do jogo
    rodando = True
    while rodando:
        for evento in pygame.event.get():
            if evento.type == pygame.QUIT:
                rodando = False

        # Movimentação do jogador
        teclas = pygame.key.get_pressed()
        if teclas[pygame.K_LEFT] and x_jogador > 0:
            x_jogador -= velocidade_jogador
        if teclas[pygame.K_RIGHT] and x_jogador < largura_tela - tamanho_jogador:
            x_jogador += velocidade_jogador
        if teclas[pygame.K_UP] and y_jogador > 0:
            y_jogador -= velocidade_jogador
        if teclas[pygame.K_DOWN] and y_jogador < altura_tela - tamanho_jogador:
            y_jogador += velocidade_jogador

        # Verifica colisão com o item
        if (x_jogador < x_item + tamanho_item and
            x_jogador + tamanho_jogador > x_item and
            y_jogador < y_item + tamanho_item and
            y_jogador + tamanho_jogador > y_item):
            # Atualiza a pontuação e reposiciona o item
            pontuacao += 1
            x_item = random.randint(0, largura_tela - tamanho_item)
            y_item = random.randint(0, altura_tela - tamanho_item)

        # Preencher a tela com fundo preto
        tela.fill(preto)

        # Desenhar o jogador e o item
        desenha_jogador(x_jogador, y_jogador)
        desenha_item(x_item, y_item)

        # Mostrar a pontuação
        mostra_pontuacao(pontuacao)

        # Atualizar a tela
        pygame.display.update()

        # Controlar a taxa de quadros (FPS)
        clock.tick(60)

    pygame.quit()

# Chama a função do jogo
jogo()
