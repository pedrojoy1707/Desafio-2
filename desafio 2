# ============================================================
# STOCKPY - SISTEMA DE GERENCIAMENTO DE ESTOQUE E VENDAS
# UNIVAP - DESAFIO 2 - ETAPAS 1 E 2
# Armazenamento exclusivamente em memoria; sem bibliotecas externas.
# ============================================================

# -------------------- DADOS DO SISTEMA --------------------

produtos = []

# Cada linha corresponde ao produto na mesma posicao de "produtos".
# As colunas representam: manha, tarde, noite e madrugada.
matriz_vendas = []

# Cada elemento registra uma operacao de venda.
historico_vendas = []

faturamento_total = 0.0
total_vendas = 0
unidades_vendidas = 0

PERIODOS = ["Manha", "Tarde", "Noite", "Madrugada"]


# -------------------- FUNCOES AUXILIARES --------------------

def ler_texto(mensagem):
    """Solicita um texto obrigatorio."""
    while True:
        valor = input(mensagem).strip()
        if valor:
            return valor
        print("Erro: esta informacao e obrigatoria.")


def ler_inteiro(mensagem, minimo=0):
    """Solicita um numero inteiro dentro do limite permitido."""
    while True:
        try:
            valor = int(input(mensagem))
            if valor >= minimo:
                return valor
            print(f"Erro: informe um numero maior ou igual a {minimo}.")
        except ValueError:
            print("Erro: digite um numero inteiro valido.")


def ler_preco(mensagem):
    """Solicita um preco maior que zero."""
    while True:
        try:
            entrada = input(mensagem).strip().replace(",", ".")
            valor = float(entrada)
            if valor > 0:
                return valor
            print("Erro: o preco deve ser maior que zero.")
        except ValueError:
            print("Erro: digite um preco valido.")


def ler_periodo():
    """Solicita o periodo comercial da venda."""
    print("\nPeriodo da venda:")
    for indice, periodo in enumerate(PERIODOS, start=1):
        print(f"{indice} - {periodo}")

    while True:
        opcao = input("Escolha o periodo (1 a 4): ").strip()
        if opcao in ("1", "2", "3", "4"):
            return int(opcao) - 1
        print("Erro: escolha um periodo entre 1 e 4.")


def buscar_indice_produto(codigo):
    """Retorna a posicao do produto ou -1 quando nao encontrado."""
    for indice, produto in enumerate(produtos):
        if produto["codigo"] == codigo:
            return indice
    return -1


def buscar_produto(codigo):
    """Localiza um produto pelo codigo, usando busca convencional."""
    indice = buscar_indice_produto(codigo)
    if indice == -1:
        return None
    return produtos[indice]


def verificar_estoque(produto):
    """Classifica a situacao do estoque."""
    if produto["quantidade"] == 0:
        return "SEM ESTOQUE"
    elif produto["quantidade"] <= produto["estoque_minimo"]:
        return "ESTOQUE BAIXO"
    return "ESTOQUE ADEQUADO"


def calcular_valor_vendido_produto(codigo):
    """Soma o faturamento gerado por um produto."""
    total = 0.0
    for venda in historico_vendas:
        if venda["codigo"] == codigo:
            total += venda["valor_total"]
    return total


# -------------------- REQUISITO 01 / MENU --------------------

def exibir_menu():
    """Apresenta o menu principal."""
    print("\n================================================")
    print("                    STOCKPY")
    print("                MENU PRINCIPAL")
    print("================================================")
    print("1  - Cadastrar produto")
    print("2  - Listar produtos")
    print("3  - Consultar produto")
    print("4  - Registrar entrada no estoque")
    print("5  - Registrar venda")
    print("6  - Consultar produtos com estoque baixo")
    print("7  - Consultar resumo de vendas")
    print("8  - Alterar cadastro de produto")
    print("9  - Excluir produto")
    print("10 - Visualizar matriz de vendas")
    print("11 - Consultar analise estatistica")
    print("12 - Consultar ranking de produtos")
    print("13 - Realizar busca recursiva")
    print("14 - Calcular valor do estoque por recursao")
    print("15 - Gerar relatorio consolidado")
    print("0  - Encerrar aplicacao")
    print("================================================")


# -------------------- REQUISITO 02 / CADASTRO --------------------

def cadastrar_produto():
    """Cadastra um produto e cria sua linha na matriz de vendas."""
    print("\n========== CADASTRO DE PRODUTO ==========")

    codigo = ler_inteiro("Codigo do produto: ", 1)
    if buscar_produto(codigo) is not None:
        print("Erro: ja existe um produto com esse codigo.")
        return

    nome = ler_texto("Nome do produto: ")
    categoria = ler_texto("Categoria do produto: ")
    preco = ler_preco("Preco unitario: R$ ")
    quantidade = ler_inteiro("Quantidade inicial em estoque: ", 0)
    estoque_minimo = ler_inteiro("Quantidade minima desejada: ", 0)

    produto = {
        "codigo": codigo,
        "nome": nome,
        "categoria": categoria,
        "preco": preco,
        "quantidade": quantidade,
        "estoque_minimo": estoque_minimo,
        "unidades_vendidas": 0
    }

    produtos.append(produto)
    matriz_vendas.append([0, 0, 0, 0])

    print("\nProduto cadastrado com sucesso!")


# -------------------- REQUISITO 03 / LISTAGEM --------------------

def listar_produtos():
    """Exibe todos os produtos cadastrados."""
    print("\n========== LISTAGEM DE PRODUTOS ==========")

    if not produtos:
        print("Nenhum produto cadastrado.")
        return

    for produto in produtos:
        print("------------------------------------------")
        print(f"Codigo: {produto['codigo']}")
        print(f"Nome: {produto['nome']}")
        print(f"Categoria: {produto['categoria']}")
        print(f"Preco unitario: R$ {produto['preco']:.2f}")
        print(f"Quantidade disponivel: {produto['quantidade']}")
        print(f"Quantidade minima: {produto['estoque_minimo']}")
        print(f"Situacao: {verificar_estoque(produto)}")
    print("------------------------------------------")


# -------------------- REQUISITO 04 / CONSULTA --------------------

def consultar_produto():
    """Exibe os dados completos de um produto."""
    print("\n========== CONSULTA DE PRODUTO ==========")
    codigo = ler_inteiro("Informe o codigo do produto: ", 1)
    produto = buscar_produto(codigo)

    if produto is None:
        print("Produto nao encontrado.")
        return

    print("\n==========================================")
    print("             CONSULTA DE PRODUTO")
    print("==========================================")
    print(f"Codigo: {produto['codigo']}")
    print(f"Produto: {produto['nome']}")
    print(f"Categoria: {produto['categoria']}")
    print(f"Preco unitario: R$ {produto['preco']:.2f}")
    print(f"Quantidade atual: {produto['quantidade']}")
    print(f"Estoque minimo: {produto['estoque_minimo']}")
    print(f"Situacao: {verificar_estoque(produto)}")
    print(f"Unidades vendidas: {produto['unidades_vendidas']}")
    print("==========================================")


# -------------------- REQUISITO 05 / ENTRADA --------------------

def registrar_entrada():
    """Adiciona unidades ao estoque."""
    print("\n========== ENTRADA NO ESTOQUE ==========")
    codigo = ler_inteiro("Codigo do produto: ", 1)
    produto = buscar_produto(codigo)

    if produto is None:
        print("Produto nao encontrado.")
        return

    quantidade = ler_inteiro("Quantidade que sera adicionada: ", 1)
    anterior = produto["quantidade"]
    produto["quantidade"] += quantidade

    print("\nEntrada registrada com sucesso!")
    print(f"Produto: {produto['nome']}")
    print(f"Estoque anterior: {anterior}")
    print(f"Quantidade adicionada: {quantidade}")
    print(f"Novo estoque: {produto['quantidade']}")


# -------------------- REQUISITO 06 / VENDA --------------------

def registrar_venda():
    """Registra uma venda, atualiza estoque, matriz e indicadores."""
    global faturamento_total, total_vendas, unidades_vendidas

    print("\n========== REGISTRO DE VENDA ==========")
    codigo = ler_inteiro("Codigo do produto: ", 1)
    indice = buscar_indice_produto(codigo)

    if indice == -1:
        print("Produto nao encontrado.")
        return

    produto = produtos[indice]
    quantidade = ler_inteiro("Quantidade que deseja vender: ", 1)

    if quantidade > produto["quantidade"]:
        print("\nVenda nao realizada!")
        print("Quantidade solicitada maior que o estoque disponivel.")
        print(f"Estoque atual: {produto['quantidade']}")
        return

    periodo = ler_periodo()
    valor_total = produto["preco"] * quantidade

    produto["quantidade"] -= quantidade
    produto["unidades_vendidas"] += quantidade
    matriz_vendas[indice][periodo] += quantidade

    faturamento_total += valor_total
    total_vendas += 1
    unidades_vendidas += quantidade

    historico_vendas.append({
        "codigo": produto["codigo"],
        "nome": produto["nome"],
        "categoria": produto["categoria"],
        "quantidade": quantidade,
        "preco_unitario": produto["preco"],
        "valor_total": valor_total,
        "periodo": periodo
    })

    print("\n==========================================")
    print("              VENDA REALIZADA")
    print("==========================================")
    print(f"Produto: {produto['nome']}")
    print(f"Periodo: {PERIODOS[periodo]}")
    print(f"Quantidade: {quantidade}")
    print(f"Preco unitario: R$ {produto['preco']:.2f}")
    print(f"Valor total: R$ {valor_total:.2f}")
    print(f"Estoque restante: {produto['quantidade']}")
    print("==========================================")


# -------------------- REQUISITO 07 / ESTOQUE BAIXO --------------------

def listar_estoque_baixo():
    """Lista produtos cuja quantidade e menor ou igual ao minimo."""
    print("\n========== PRODUTOS COM ESTOQUE BAIXO ==========")
    encontrados = False

    for produto in produtos:
        if produto["quantidade"] <= produto["estoque_minimo"]:
            encontrados = True
            print("------------------------------------------")
            print(f"Codigo: {produto['codigo']}")
            print(f"Nome: {produto['nome']}")
            print(f"Quantidade atual: {produto['quantidade']}")
            print(f"Quantidade minima: {produto['estoque_minimo']}")
            print(f"Situacao: {verificar_estoque(produto)}")

    if not encontrados:
        print("Nao existem produtos em situacao de alerta.")


# -------------------- REQUISITO 08 / RESUMO DE VENDAS --------------------

def resumo_vendas():
    """Apresenta os indicadores gerais de vendas da primeira etapa."""
    print("\n========== RESUMO GERAL DE VENDAS ==========")
    total_produtos = len(produtos)
    produtos_em_alerta = 0

    for produto in produtos:
        if produto["quantidade"] <= produto["estoque_minimo"]:
            produtos_em_alerta += 1

    ticket_medio = faturamento_total / total_vendas if total_vendas > 0 else 0.0

    print(f"Total de produtos: {total_produtos}")
    print(f"Total de vendas: {total_vendas}")
    print(f"Unidades vendidas: {unidades_vendidas}")
    print(f"Faturamento: R$ {faturamento_total:.2f}")
    print(f"Ticket medio: R$ {ticket_medio:.2f}")
    print(f"Produtos em alerta: {produtos_em_alerta}")

    if total_vendas == 0:
        print("Nenhuma venda foi realizada ate o momento.")


# -------------------- REQUISITO 09 / ALTERAR E EXCLUIR --------------------

def alterar_produto():
    """Permite alterar nome, categoria, preco e estoque minimo."""
    print("\n========== ALTERACAO DE PRODUTO ==========")
    codigo = ler_inteiro("Codigo do produto: ", 1)
    produto = buscar_produto(codigo)

    if produto is None:
        print("Produto nao encontrado.")
        return

    while True:
        print("\nO que deseja alterar?")
        print("1 - Nome")
        print("2 - Categoria")
        print("3 - Preco unitario")
        print("4 - Estoque minimo")
        print("0 - Finalizar alteracao")
        opcao = input("Opcao: ").strip()

        match opcao:
            case "1":
                produto["nome"] = ler_texto("Novo nome: ")
                print("Nome atualizado.")
            case "2":
                produto["categoria"] = ler_texto("Nova categoria: ")
                print("Categoria atualizada.")
            case "3":
                produto["preco"] = ler_preco("Novo preco: R$ ")
                print("Preco atualizado.")
            case "4":
                produto["estoque_minimo"] = ler_inteiro("Novo estoque minimo: ", 0)
                print("Estoque minimo atualizado.")
            case "0":
                print("Alteracao finalizada.")
                break
            case _:
                print("Opcao invalida.")


def excluir_produto():
    """Exclui somente produtos que nunca tiveram vendas."""
    print("\n========== EXCLUSAO DE PRODUTO ==========")
    codigo = ler_inteiro("Codigo do produto: ", 1)
    indice = buscar_indice_produto(codigo)

    if indice == -1:
        print("Produto nao encontrado.")
        return

    produto = produtos[indice]

    if produto["unidades_vendidas"] > 0:
        print("Exclusao impedida: o produto possui historico de vendas.")
        return

    print(f"Produto: {produto['nome']}")
    confirmacao = input("Confirma a exclusao? (S/N): ").strip().upper()

    if confirmacao == "S":
        produtos.pop(indice)
        matriz_vendas.pop(indice)
        print("Produto excluido com sucesso.")
    else:
        print("Exclusao cancelada.")


# -------------------- REQUISITO 10 / MATRIZ DE VENDAS --------------------

def visualizar_matriz_vendas():
    """Exibe a matriz de unidades vendidas por produto e periodo."""
    print("\n========== MATRIZ DE VENDAS ==========")

    if not produtos:
        print("Nenhum produto cadastrado.")
        return

    print(f"{'Codigo':<10} {'Produto':<22} {'Manha':>8} {'Tarde':>8} {'Noite':>8} {'Madrug.':>8} {'Total':>8}")
    print("-" * 78)

    totais_periodos = [0, 0, 0, 0]

    for indice, produto in enumerate(produtos):
        linha = matriz_vendas[indice]
        total_produto = sum(linha)

        for coluna in range(4):
            totais_periodos[coluna] += linha[coluna]

        print(
            f"{produto['codigo']:<10} "
            f"{produto['nome'][:21]:<22} "
            f"{linha[0]:>8} {linha[1]:>8} {linha[2]:>8} "
            f"{linha[3]:>8} {total_produto:>8}"
        )

    print("-" * 78)
    print(
        f"{'TOTAL':<32} {totais_periodos[0]:>8} "
        f"{totais_periodos[1]:>8} {totais_periodos[2]:>8} "
        f"{totais_periodos[3]:>8} {sum(totais_periodos):>8}"
    )


# -------------------- REQUISITO 11 / ANALISE ESTATISTICA --------------------

def consultar_analise_estatistica():
    """Apresenta indicadores estatisticos das operacoes comerciais."""
    print("\n========== ANALISE ESTATISTICA ==========")

    ticket_medio = faturamento_total / total_vendas if total_vendas else 0.0

    valor_estoque = 0.0
    for produto in produtos:
        valor_estoque += produto["preco"] * produto["quantidade"]

    produtos_vendidos = [
        produto for produto in produtos if produto["unidades_vendidas"] > 0
    ]

    print(f"Faturamento total: R$ {faturamento_total:.2f}")
    print(f"Total de unidades vendidas: {unidades_vendidas}")
    print(f"Ticket medio por operacao: R$ {ticket_medio:.2f}")

    if produtos_vendidos:
        mais_vendido = sorted(
            produtos_vendidos,
            key=lambda p: (-p["unidades_vendidas"], p["nome"].casefold())
        )[0]
        menos_vendido = sorted(
            produtos_vendidos,
            key=lambda p: (p["unidades_vendidas"], p["nome"].casefold())
        )[0]

        print(
            f"Produto mais vendido: {mais_vendido['nome']} "
            f"({mais_vendido['unidades_vendidas']} unidades)"
        )
        print(
            f"Produto menos vendido: {menos_vendido['nome']} "
            f"({menos_vendido['unidades_vendidas']} unidades)"
        )
    else:
        print("Produto mais vendido: nenhuma venda registrada.")
        print("Produto menos vendido: nenhuma venda registrada.")

    if historico_vendas:
        maior_venda = max(historico_vendas, key=lambda v: v["valor_total"])
        menor_venda = min(historico_vendas, key=lambda v: v["valor_total"])
        print(f"Maior venda: R$ {maior_venda['valor_total']:.2f} - {maior_venda['nome']}")
        print(f"Menor venda: R$ {menor_venda['valor_total']:.2f} - {menor_venda['nome']}")
    else:
        print("Maior venda: nenhuma venda registrada.")
        print("Menor venda: nenhuma venda registrada.")

    print(f"Valor estimado do estoque: R$ {valor_estoque:.2f}")
    print("Observacao: valor calculado pelo preco atual de venda.")


# -------------------- REQUISITO 12 / RANKING --------------------

def consultar_ranking():
    """Exibe ranking decrescente; empate e resolvido pelo nome."""
    print("\n========== RANKING DE PRODUTOS MAIS VENDIDOS ==========")

    vendidos = [
        produto for produto in produtos if produto["unidades_vendidas"] >= 1
    ]

    if not vendidos:
        print("Ainda nao existem produtos vendidos.")
        return

    # sorted cria uma nova lista e preserva a ordem original dos cadastros.
    ranking = sorted(
        vendidos,
        key=lambda p: (-p["unidades_vendidas"], p["nome"].casefold())
    )

    for posicao, produto in enumerate(ranking, start=1):
        faturamento_produto = calcular_valor_vendido_produto(produto["codigo"])
        print("------------------------------------------")
        print(f"Posicao: {posicao}")
        print(f"Codigo: {produto['codigo']}")
        print(f"Nome: {produto['nome']}")
        print(f"Categoria: {produto['categoria']}")
        print(f"Unidades vendidas: {produto['unidades_vendidas']}")
        print(f"Faturamento acumulado: R$ {faturamento_produto:.2f}")


# -------------------- REQUISITO 13 / BUSCA RECURSIVA --------------------

def buscar_produto_recursivo(lista, codigo, indice=0):
    """Busca um codigo por recursividade, sem for ou while."""
    # Caso-base: chegou ao final da lista.
    if indice >= len(lista):
        return None

    # Caso-base: encontrou o produto.
    if lista[indice]["codigo"] == codigo:
        return lista[indice]

    # Chamada recursiva: verifica a proxima posicao.
    return buscar_produto_recursivo(lista, codigo, indice + 1)


def realizar_busca_recursiva():
    """Solicita um codigo e compara busca recursiva e convencional."""
    print("\n========== BUSCA RECURSIVA ==========")
    codigo = ler_inteiro("Codigo do produto: ", 1)

    resultado_recursivo = buscar_produto_recursivo(produtos, codigo)
    resultado_convencional = buscar_produto(codigo)

    if resultado_recursivo is None:
        print("Busca recursiva: produto nao encontrado (None).")
    else:
        print(
            "Busca recursiva encontrou: "
            f"{resultado_recursivo['nome']} - codigo {resultado_recursivo['codigo']}"
        )

    if resultado_recursivo == resultado_convencional:
        print("Comparacao: os resultados das duas buscas sao iguais.")
    else:
        print("Comparacao: os resultados das buscas sao diferentes.")


# -------------------- REQUISITO 14 / SOMA RECURSIVA DO ESTOQUE --------------------

def calcular_valor_estoque_recursivo(lista, indice=0):
    """Soma recursivamente preco vezes quantidade de cada produto."""
    # Caso-base: todos os produtos foram processados.
    if indice >= len(lista):
        return 0.0

    produto = lista[indice]
    valor_produto = produto["preco"] * produto["quantidade"]

    # Soma o valor atual ao resultado da proxima chamada recursiva.
    return valor_produto + calcular_valor_estoque_recursivo(lista, indice + 1)


def calcular_e_exibir_estoque_recursivo():
    """Executa e apresenta o calculo recursivo do estoque."""
    valor = calcular_valor_estoque_recursivo(produtos)
    print("\n========== VALOR DO ESTOQUE POR RECURSAO ==========")
    print(f"Valor estimado do estoque: R$ {valor:.2f}")


# -------------------- REQUISITO 15 / RELATORIO CONSOLIDADO --------------------

def gerar_relatorio_consolidado():
    """Apresenta indicadores gerenciais das duas etapas."""
    print("\n========== RELATORIO GERENCIAL CONSOLIDADO ==========")

    total_categorias = len(set(
        produto["categoria"].casefold() for produto in produtos
    ))

    total_disponivel = sum(produto["quantidade"] for produto in produtos)

    ticket_medio = faturamento_total / total_vendas if total_vendas else 0.0
    valor_estoque = calcular_valor_estoque_recursivo(produtos)

    produtos_em_alerta = [
        produto for produto in produtos
        if produto["quantidade"] <= produto["estoque_minimo"]
    ]

    print(f"Produtos cadastrados: {len(produtos)}")
    print(f"Categorias existentes: {total_categorias}")
    print(f"Unidades disponiveis: {total_disponivel}")
    print(f"Unidades vendidas: {unidades_vendidas}")
    print(f"Operacoes de venda: {total_vendas}")
    print(f"Faturamento acumulado: R$ {faturamento_total:.2f}")
    print(f"Ticket medio: R$ {ticket_medio:.2f}")
    print(f"Valor estimado do estoque: R$ {valor_estoque:.2f}")

    print(f"Produtos com estoque baixo ou zerado: {len(produtos_em_alerta)}")

    if produtos_vendidos := [
        p for p in produtos if p["unidades_vendidas"] > 0
    ]:
        mais_vendido = sorted(
            produtos_vendidos,
            key=lambda p: (-p["unidades_vendidas"], p["nome"].casefold())
        )[0]
        maior_faturamento = max(
            produtos_vendidos,
            key=lambda p: (calcular_valor_vendido_produto(p["codigo"]),
                           p["nome"].casefold())
        )
        print(f"Produto mais vendido: {mais_vendido['nome']}")
        print(f"Produto com maior faturamento: {maior_faturamento['nome']}")
    else:
        print("Produto mais vendido: sem vendas registradas.")
        print("Produto com maior faturamento: sem vendas registradas.")

    faturamento_categoria = {}
    for venda in historico_vendas:
        chave = venda["categoria"]
        if chave not in faturamento_categoria:
            faturamento_categoria[chave] = 0.0
        faturamento_categoria[chave] += venda["valor_total"]

    if faturamento_categoria:
        categoria_lider = sorted(
            faturamento_categoria.items(),
            key=lambda item: (-item[1], item[0].casefold())
        )[0]
        print(f"Categoria com maior faturamento: {categoria_lider[0]}")
    else:
        print("Categoria com maior faturamento: sem vendas registradas.")

    totais_periodos = [0, 0, 0, 0]
    for linha in matriz_vendas:
        for coluna in range(4):
            totais_periodos[coluna] += linha[coluna]

    maior_total_periodo = max(totais_periodos) if totais_periodos else 0
    if maior_total_periodo > 0:
        periodo_lider = totais_periodos.index(maior_total_periodo)
        print(
            "Periodo com mais unidades vendidas: "
            f"{PERIODOS[periodo_lider]} ({maior_total_periodo} unidades)"
        )
    else:
        print("Periodo com mais unidades vendidas: sem vendas registradas.")

    print("======================================================")


# -------------------- PROGRAMA PRINCIPAL / MENU --------------------

def main():
    """Controla a execucao do StockPy."""
    while True:
        exibir_menu()
        opcao = input("Informe a opcao desejada: ").strip()

        match opcao:
            case "1":
                cadastrar_produto()
            case "2":
                listar_produtos()
            case "3":
                consultar_produto()
            case "4":
                registrar_entrada()
            case "5":
                registrar_venda()
            case "6":
                listar_estoque_baixo()
            case "7":
                resumo_vendas()
            case "8":
                alterar_produto()
            case "9":
                excluir_produto()
            case "10":
                visualizar_matriz_vendas()
            case "11":
                consultar_analise_estatistica()
            case "12":
                consultar_ranking()
            case "13":
                realizar_busca_recursiva()
            case "14":
                calcular_e_exibir_estoque_recursivo()
            case "15":
                gerar_relatorio_consolidado()
            case "0":
                print("\nEncerrando o StockPy...")
                print("Obrigado por utilizar nosso sistema!")
                break
            case _:
                print("\nERRO: opcao invalida!")
                print("Escolha uma opcao entre 0 e 15.")


# Inicia a aplicacao.
main()
