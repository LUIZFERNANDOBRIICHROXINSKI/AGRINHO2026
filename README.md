# AGRINHO2026
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Agro Forte</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <!-- Cabeçalho -->
    <header>
        <div class="container">
            <h1>Agro Forte</h1>
            <nav>
                <ul>
                    <li><a href="#sobre">Sobre</a></li>
                    <li><a href="#produtos">Produtos</a></li>
                    <li><a href="#contato">Contato</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Seção Sobre -->
    <section id="sobre">
        <div class="container">
            <h2>Sobre a Agro Forte</h2>
            <p>A Agro Forte é uma empresa dedicada à inovação no setor agrícola, oferecendo soluções que aumentam a produtividade e respeitam o meio ambiente.</p>
        </div>
    </section>

    <!-- Seção Produtos -->
    <section id="produtos">
        <div class="container">
            <h2>Nossos Produtos</h2>
            <div class="produtos-lista">
                <div class="produto">
                    <h3>Adubos Naturais</h3>
                    <p>Melhore a qualidade do solo com nossos adubos ecológicos e sustentáveis.</p>
                </div>
                <div class="produto">
                    <h3>Equipamentos Agrícolas</h3>
                    <p>Máquinas modernas para aumentar a eficiência no campo.</p>
                </div>
                <div class="produto">
                    <h3>Sementes Selecionadas</h3>
                    <p>Sementes de alta performance, resistentes a pragas e clima.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Seção Contato -->
    <section id="contato">
        <div class="container">
            <h2>Contato</h2>
            <form id="contato-form">
                <input type="text" placeholder="Nome" required>
                <input type="email" placeholder="Email" required>
                <textarea placeholder="Mensagem" required></textarea>
                <button type="submit">Enviar</button>
            </form>
        </div>
    </section>

    <!-- Rodapé -->
    <footer>
        <div class="container">
            <p>&copy; 2026 Agro Forte. Todos os direitos reservados.</p>
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>
