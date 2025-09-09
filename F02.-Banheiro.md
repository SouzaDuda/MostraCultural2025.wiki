<h3> Integrantes da Dupla e funções desempenhadas:</h3>
Gabriel Gaudí: Programação e mecânicas<br>
Susana Correia: Parte visual
<br>

<h3> Descrição da cena: </h3>
<p> Nessa cena, o player precisa mover algumas peças para que consiga completar a fase. Ao mover as peças e colocá-las todas nas posições corretas, o player terá concluído a fase.
<br>

<h3>Vídeo Gameplay:</h3>

[Vídeo Youtube](https://youtu.be/S8CohhnRh7U?si=USz1csnWAMbrtjKE)


[Link do drive](https://drive.google.com/drive/folders/1bviMnw-2XRVUGP_M4LbSvkFspD9A8uQy?usp=drive_link)

<h3> Imagens: </h3>

![1](https://github.com/user-attachments/assets/f7e07773-05b3-40e9-9b3c-b1f2c8396c53)<br>

![2](https://github.com/user-attachments/assets/092241d7-f65e-4c0e-8c77-d4b153486527)<br>

![3](https://github.com/user-attachments/assets/7e02cc5f-9540-4418-bdf0-d9346d8602a4)<br>



# Scripts
## MoverAzulejo
```csharp
Vector3 localMouse;
public Transform azulejoSelecionado;
[SerializeField] private Transform espaçoVazio;
public GameObject azulejosColoridos;
public bool[] ChecaPosicoes = new bool[4];

void Update()
{
    Ray raioMouse = Camera.main.ScreenPointToRay(Input.mousePosition);

    if (Input.GetMouseButton(0))
    {
        if (Physics.Raycast(raioMouse, out RaycastHit selecionaAzulejo) && selecionaAzulejo.collider.gameObject.CompareTag("Azulejo"))
        {
            
            if (Vector3.Distance(espaçoVazio.position, selecionaAzulejo.collider.transform.position) < 0.5)
            {
                if (VerificarAzulejos())
                {
                    azulejosColoridos.SetActive(false);
                }

                azulejoSelecionado = selecionaAzulejo.collider.gameObject.transform;
                Vector3 ultimoVazio = espaçoVazio.position;
                espaçoVazio.position = azulejoSelecionado.position;
                azulejoSelecionado.position = ultimoVazio;
            }
        }
    }
}

bool VerificarAzulejos()
{
    for (int i = 0; i < ChecaPosicoes.Length; ++i)
    {
        if (ChecaPosicoes[i] == false)
        { 
            return false;
        }
    }
    return true;
}
```

<h3>Atributos:</h3>
<ul>
<li>azulejoSelecionado: guarda o componente Transform do objeto clicado pelo jogador para movê-lo</li>
<li>espaçoVazio: guarda o espaço na grade que está vago e podem receber um azulejo</li>
<li>azuleijosColoridos: objeto pai contendo os azulejos laranjas que devem ser encaixados</li>
<li>ChecaPosicoes: array de booleanos, cada um relacionado a um dos azulejos que devem ser posicionados</li>
<li>raioMouse: raio 3D que define o ponto da tela onde o jogador clicou</li>
<li>selecionaAzulejo: guarda dados o objeto acertado pelo raio, ou seja, o azulejo clicado pelo jogador</li>
<li>ultimoVazio: a posição do espaço vago quando o jogador clica em um azulejo</li>
</ul>
<h3>Métodos</h3>
<ul>
<li>Camera.main.ScreenPointToRay(Input.mousePosition): recebe a posição do cursor dentro da tela e, a partir da câmera principal, usa da posição para criar um raio saindo dela e indo na direção para qual a câmera está olhando.</li>
<li>Input.GetMouseButton(0): enquanto o botão esquerdo do mouse(valor 0) for pressionado, produz um Raycast</li>
<li>Physics.Raycast(raioMouse, out RaycastHit selecionaAzulejo): utiliza o raio já criado pelo mouse, passando o objeto acertado em 'selecionaAzulejo'. Caso a tag dele seja Azulejo, marcando que é um azulejo movível, continua a condicional</li>
<li>Vector3.Distance: calcula a distância entre dois vetores para verificar se o azulejo clicado está adjacente ao espaço vago. Condicional separada da anterior para facilitar leitura.
Então, troca a posição do azulejo clicado com a dos espaço vago</li>
<li>VerificarAzulejos: toda vez que um azulejo é movido, checa cada valor da lista que marca se os 4 azulejos laranjas estão na posição correta. Só retorna 'true' após verificar que todos os valores são 'true'</li>
</ul>

## ChecarPosicao
```csharp
    [SerializeField] Vector3 posicaoCorreta;
    public bool estaPosicionado;
    public MoverAzulejo moverAzulejo;
    public int indexAzulejo;

    void Update()
    {
        if (Vector3.Distance(transform.position, posicaoCorreta) < 0.8)
        {

            moverAzulejo.ChecaPosicoes[indexAzulejo] = true;
        }
        else
        {
            moverAzulejo.ChecaPosicoes[indexAzulejo] = false;
        }
    }
```
<h3>Atributos</h3>
<ul>
<li>posicaoCorreta: posição onde um dos azulejos deve estar</li>
<li>moverAzulejo: referência ao script de mesmo nome, para acessar a lista que marca quantos azulejos estão corretamente posicionados</li>
<li>indexAzulejo: número que diferencias cada um dos azulejos na lista 'ChecaPosicoes'</li>
</ul>
<h3>Métodos</h3>

 - Vector3.Distance: com uma instância em cada um dos 4 azulejos laranjas, verifica se eles estão próximos o suficiente de uma certa posição, garantindo que estejam em uma das 4 posições corretas.
 Então, marca se o azulejo correspondente à esta instância está no lugar certo ou não.

## IniciaCutscene
```csharp
    public Animator camAnim;
    public Animator azulejoAnim;
    public GameObject jogadorControle;

    void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            camAnim.SetBool("iniciar", true);
            jogadorControle.SetActive(false);
            azulejoAnim.SetBool("cair", true);
            Cursor.visible = true;
            Cursor.lockState = CursorLockMode.Confined;
        }
```
<h3>Atributos</h3>
<ul>
<li>camAnim: o controlador de animações da câmera do jogo</li>
<li>azulejoAnim: o controlador de animções do azulejo que cai durante a cena</li>
<li>jogadorControle: o objeto correspondente ao jogador</li>
<li>Cursor.visible: deixa o cursor visível dentro do jogo</li>
<li>CursorLockMode.Confined: permite com que o jogador mova o cursor, mas ele fica limitado para a tela do jogo</li>
</ul>

<h3>Métodos</h3>
<ul>
<li>OnTriggerEnter: é ativado quando algum colisor entra em contato com o objeto, marcado como 'trigger' para que o jogador possa atravessá-lo</li>
<li>CompareTag: verifica se a tag do objeto que colidiu é 'Player', para o jogador</li>
<li>SetBool: altera o valor de um parâmetro booleano no Animator, iniciando a cutscene com a câmera onde o jogador vê o azulejo cainda</li>
<li>SetActive: ativa ou desativa um gameobject. Destiva o jogador, pois ele não se moverá mais</li>
</ul>
