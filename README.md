# cidadania-digital-e-inteligencia-artificial<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cidadania Digital e IA: Combate às Deepfakes</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <div class="header-container">
            <h1>Cidadania Digital & Inteligência Artificial</h1>
            <p>O Impacto das Deepfakes e da Desinformação na Sociedade</p>
        </div>
    </header>

    <nav>
        <a href="#sobre">O Problema</a>
        <a href="#deepfakes">O que são Deepfakes?</a>
        <a href="#identificar">Como Identificar</a>
        <a href="#quiz-section">Teste seus Conhecimentos</a>
    </nav>

    <main class="container">
        
        <section id="sobre" class="card">
            <h2>A Era da Desinformação Automatizada</h2>
            <p>A Inteligência Artificial revolucionou o mundo, mas também trouxe grandes desafios para a **Cidadania Digital**. Hoje, robôs e algoritmos conseguem criar e espalhar <em>Fake News</em> em uma velocidade sem precedentes, manipulando a opinião pública e gerando desconfiança.</p>
            <p>Ser um cidadão digital consciente significa desenvolver um olhar crítico sobre tudo o que consumimos e compartilhamos no ambiente virtual.</p>
        </section>

        <section id="deepfakes" class="card">
            <h2>O Perigo das Deepfakes</h2>
            <p>As <strong>Deepfakes</strong> são vídeos, áudios ou fotos criados por meio de algoritmos de Inteligência Artificial profunda (Deep Learning). Elas conseguem substituir o rosto e a voz de pessoas reais de forma assustadoramente convincente, fazendo-as dizer ou fazer coisas que nunca aconteceram.</p>
            <blockquote>"A tecnologia evoluiu tanto que já não podemos acreditar cegamente apenas no que nossos olhos veem."</blockquote>
        </section>

        <section id="identificar" class="card">
            <h2>Guia de Sobrevivência Digital: Como Identificar Mídias Manipuladas</h2>
            <p>Fique atento a estes pequenos detalhes que as IAs ainda têm dificuldade de reproduzir perfeitamente:</p>
            <ul class="dicas-lista">
                <li><strong>Olhos e Piscar:</strong> Muitas deepfakes mostram pessoas que piscam pouco ou de forma irregular. Repare se o reflexo nos olhos parece natural.</li>
                <li><strong>Sincronia labial:</strong> Preste atenção se o movimento da boca combina exatamente com o som das palavras faladas.</li>
                <li><strong>Bordas e Iluminação:</strong> Procure por borrões perto das orelhas, cabelos, pescoço ou sombras que parecem não fazer sentido com o ambiente.</li>
                <li><strong>Emoções e Expressões:</strong> Expressões rígidas ou rostos perfeitamente simétricos e sem rugas de expressão naturais costumam indicar manipulação.</li>
            </ul>
        </section>

        <section id="quiz-section" class="card">
            <h2>Quiz: Você sabe navegar com segurança?</h2>
            <p>Teste sua habilidade em identificar situações de risco na internet respondendo às questões abaixo:</p>
            
            <div id="quiz-container">
                <div class="questao">
                    <p class="pergunta-texto">1. Você recebeu um vídeo bombástico de um político famoso no WhatsApp. Qual deve ser seu primeiro passo?</p>
                    <label class="opcao"><input type="radio" name="q1" value="errado"> Compartilhar imediatamente nos grupos de amigos e familiares.</label>
                    <label class="opcao"><input type="radio" name="q1" value="correto"> Buscar o assunto em portais de notícias confiáveis e checar as fontes antes de repassar.</label>
                </div>

                <div class="questao">
                    <p class="pergunta-texto">2. Ao analisar uma foto suspeita, você nota que as texturas da pele estão excessivamente lisas e os fundos ligeiramente distorcidos. O que isso pode indicar?</p>
                    <label class="opcao"><input type="radio" name="q2" value="correto"> Fortes indícios de imagem gerada ou manipulada por Inteligência Artificial.</label>
                    <label class="opcao"><input type="radio" name="q2" value="errado"> Apenas um efeito comum causado pela câmera de um celular antigo.</label>
                </div>

                <div class="questao">
                    <p class="pergunta-texto">3. O que define uma postura correta de Cidadania Digital?</p>
                    <label class="opcao"><input type="radio" name="q3" value="errado"> Acreditar em tudo o que grandes influenciadores dizem sem questionar.</label>
                    <label class="opcao"><input type="radio" name="q3" value="correto"> Duvidar de conteúdos alarmistas, checar fatos e combater o discurso de ódio.</label>
                </div>

                <button id="btn-enviar" onclick="verificarRespostas()">Verificar Pontuação</button>
                <div id="resultado-quiz"></div>
            </div>
        </section>

    </main>

    <footer>
        <p>&copy; 2026 - Projeto de Recuperação Prática: Educação Digital e IA.</p>
        <p>Desenvolvido para conscientização escolar sobre Segurança na Internet.</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
