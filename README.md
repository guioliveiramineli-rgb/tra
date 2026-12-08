# Mapa oficial: 0 = livre e 1 = obstaculo
mapa = [
    [0,0,0,0,1,0,0,0,0,0,0,0],
    [0,1,1,0,1,0,1,1,1,1,0,0],
    [0,1,0,0,0,0,0,0,0,1,0,0],
    [0,1,0,1,1,1,1,1,0,1,0,0],
    [0,0,0,1,0,0,0,1,0,0,0,0],
    [1,1,0,1,0,1,0,1,1,1,1,0],
    [0,0,0,0,0,1,0,0,0,0,1,0],
    [0,1,1,1,1,1,1,1,1,0,1,0],
    [0,0,0,0,0,0,0,0,0,0,0,0],
    [0,0,1,1,1,0,0,1,1,1,0,0]
]

# Calcula a distancia de Manhattan
def h(a,b):
    return abs(a[0]-b[0])+abs(a[1]-b[1])


# Funcao principal do algoritmo A*
def astar(inicio,fim):

    aberta=[inicio]  # Pontos que serao analisados
    g={inicio:0}     # Custo desde o inicio
    pais={}          # Guarda o ponto anterior
    fechada=[]       # Pontos ja analisados

    while len(aberta)>0:

        # Escolhe o ponto com menor valor F = G + H
        melhor=0
        i=1

        while i<len(aberta):
            if g[aberta[i]]+h(aberta[i],fim)<g[aberta[melhor]]+h(aberta[melhor],fim):
                melhor=i
            i+=1

        atual=aberta.pop(melhor)

        # Verifica se chegou ao destino
        if atual==fim:
            caminho=[fim]

            # Reconstrói o caminho ate a origem
            while caminho[-1]!=inicio:
                caminho.append(pais[caminho[-1]])

            caminho.reverse()
            return caminho,len(fechada)

        fechada.append(atual)

        # Movimentos permitidos: cima, baixo, esquerda e direita
        mov=[(-1,0),(1,0),(0,-1),(0,1)]
        i=0

        while i<4:
            r=atual[0]+mov[i][0]
            c=atual[1]+mov[i][1]
            v=(r,c)
            i+=1

            # Verifica se o ponto esta dentro do mapa
            if r<0 or r>=10 or c<0 or c>=12:
                continue

            # Ignora os obstaculos
            if mapa[r][c]==1:
                continue

            # Verifica se o ponto ja foi analisado
            j=0
            existe=False

            while j<len(fechada):
                if fechada[j]==v:
                    existe=True
                j+=1

            if existe:
                continue

            # Calcula o custo do novo movimento
            novo=g[atual]+1

            if v not in g or novo<g[v]:
                g[v]=novo
                pais[v]=atual

               
                if aberta.count(v)==0:
                    aberta.append(v)

    return None,len(fechada)


# Funcao que mostra o resultado do teste
def executar(nome,a,b):

    print("\n",nome)
    caminho,fechadas=astar(a,b)

    if caminho==None:
        print("Caminho nao encontrado!")
        return

    # Mostra o custo e a rota encontrada
    print("Custo:",len(caminho)-1)
    print("Celulas analisadas:",fechadas)
    print("Rota:",caminho)

    # Mostra o mapa com o caminho
    i=0
    while i<10:
        j=0

        while j<12:
            p=(i,j)

            if p==a:
                print("A",end=" ")
            elif p==b:
                print("B",end=" ")
            elif mapa[i][j]==1:
                print("#",end=" ")
            elif caminho.count(p)>0:
                print("*",end=" ")
            else:
                print(".",end=" ")

            j+=1

        print()
        i+=1


TESTE 1: CAMINHO DE IDA E VOLTA
executar("TESTE 1 IDA",(0,0),(4,5))
executar("TESTE 1 VOLTA",(4,5),(0,0))

TESTE 2: CAMINHO DE IDA E VOLTA
executar("TESTE 2 IDA",(0,0),(9,11))
executar("TESTE 2 VOLTA",(9,11),(0,0))
