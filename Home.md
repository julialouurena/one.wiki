<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cadastro</title>
    <link rel="icon" type="image/x-icon" href="src/logs.jpg">
    <link rel="stylesheet" href="cadastro.css"> <!-- Corrected the href attribute -->
</head>
<body>
    
    <div class="centralizado">
        <section id="formulario-cadastro">
            <h2>Formulário de Cadastro</h2>
            <form id="form-cadastro" action="/salvar_cadastro" method="POST">
                <label for="nome">Nome:</label>
                <input type="text" id="nome" name="nome" required>
                <br>
                <label for="email">Email:</label>
                <input type="email" id="email" name="email" required> 
                <br>
                <label for="senha">Senha:</label> 
                <input type="password" id="senha" name="senha" required> 
                <br>
                <button type="submit">Salvar Cadastro</button>
            </form>
        </section>
    </div>

    <script>
        document.getElementById('form-cadastro').addEventListener('submit', function(event) {
            event.preventDefault();
            window.location.href = 'menu.html';
        });
    </script>
    
</body>
</html>