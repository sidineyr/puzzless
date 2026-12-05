# Puzzless — jogo de memória visual

Experimento educativo de Sidiney Rodrigues para observar, memorizar e reproduzir posições em uma grade. A versão principal funciona no navegador.

**[Abrir o jogo](https://sidineyr.github.io/puzzless/)**

## Como funciona esta versão

1. O jogo apresenta seis posições em uma grade 6 × 6, uma por linha e coluna.
2. Os círculos piscam três vezes, em alternâncias de 500 ms, durante cerca de três segundos.
3. Quando o padrão desaparece, selecione as seis posições. É possível desmarcar uma posição antes de completar a seleção.
4. A seleção é conferida automaticamente ao marcar a sexta posição. Cada rodada permite 30 segundos.
5. Dois acertos consecutivos mostram a mensagem final e a ilustração de prêmio. Um erro ou tempo esgotado reinicia a sequência.

Estas regras descrevem index.html e script.js. A documentação antiga citava CasinoHackGame.py, três rodadas e dois minutos; esse arquivo não está presente e essas instruções foram substituídas.

## Uso pedagógico e limites

Antes de jogar, combine uma estratégia: memorizar por linhas, por colunas ou por relações entre posições. Depois, relate o que ajudou e o que dificultou lembrar o padrão. Essa reflexão é uma proposta de atividade, não uma alegação de melhora cognitiva comprovada.

O protótipo inicia automaticamente e tem limite de tempo. A grade atual depende de seleção visual por ponteiro; ainda precisa de alternativa sem cronômetro e de revisão de acesso por teclado e leitor de tela. Não é apresentado como recurso universalmente acessível.

## Executar localmente

Abra index.html no navegador, ou use:

    python3 -m http.server 8080

Depois abra http://localhost:8080. A versão web não requer Pillow ou Tkinter. Os scripts Python da pasta são exercícios separados.

## Licença e créditos

A raiz consultada não contém o arquivo LICENSE anteriormente citado. Portanto, esta documentação não declara uma licença MIT geral. Antes de redistribuir, confirme com o mantenedor as condições do código e da imagem pineapple.png. A disponibilidade pública, por si só, não é apresentada aqui como permissão de reutilização.

## English

An experimental browser-based visual memory game: a 6 × 6 grid, six positions, 30 seconds per round and two consecutive correct rounds. Open index.html; the previously documented CasinoHackGame.py is absent. The current grid requires pointer-based visual interaction and further accessibility work. No cognitive benefit has been established. General reuse terms and image rights need confirmation.

## Español

Juego experimental de memoria visual en el navegador: cuadrícula 6 × 6, seis posiciones, 30 segundos por ronda y dos aciertos consecutivos. Abra index.html; el archivo CasinoHackGame.py antes mencionado no está disponible. La cuadrícula actual depende de interacción visual con puntero y requiere mejoras de accesibilidad. No se ha demostrado un beneficio cognitivo. Deben confirmarse las condiciones de reutilización y los derechos de la imagen.
