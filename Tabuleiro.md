**Responsável**

Maria Eduarda da Silva Souza

## Descrição da cena

A cena é bem simples sendo composta por um plano verde, um castelo (para representar Harry Potter) e as casinhas ao redor desse castelo para representar que o jogador está em um tabuleiro. <br>
O jogador andará nessas casinhas e toda vez que pressionar a tecla "R" um dado de 1 a 4 será rolado, que representa a quantidade de casas a serem percorridas pelo jogador. Essas casas podem conter uma tag "Fase" caso o jogador entre em contato com algum, toda vez que entrar em contato o player será teletransportado para a fase.<br>
<br>
**Asset utilizado** (somente para o básico do castelo): https://assetstore.unity.com/packages/3d/environments/dungeons/medieval-castle-pack-lite-51230 <br>
<br>
**Link do jogo zipado:** https://drive.google.com/drive/folders/1JSBDSnRsi4ELECNPBrLGANHEPOtZZaF-?usp=sharin

## Vídeo

https://github.com/user-attachments/assets/b1d25ec6-d97d-47cc-86b5-7d76ca088340

## Códigos (comentados)

Link, códigos (limpo): https://github.com/SouzaDuda/MostraCultural2025/tree/main/Scripts

**Rota.cs**

```csharp

using System.Collections.Generic;
using UnityEngine; 

public class Rota : MonoBehaviour
    public List<Transform> pontosDaRota = new List<Transform>(); // cria uma lista de pontos (transform) que formam a rota

    private void OnDrawGizmos() // função que desenha no editor do unity (não aparece no jogo)
    {
        Gizmos.color = Color.green; // define a cor do desenho como verde

        for (int i = 0; i < pontosDaRota.Count - 1; i++) // percorre os pontos da rota até o penúltimo
        {
            if (pontosDaRota[i] != null && pontosDaRota[i + 1] != null) // verifica se os pontos não são nulos
            {
                Gizmos.DrawLine(pontosDaRota[i].position, pontosDaRota[i + 1].position); // desenha uma linha entre dois pontos
            }
        }
    }
}

```

PlayerMover.cs

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;

public class PlayerMover : MonoBehaviour
{
    public Rota rota; // referência ao objeto com a rota (lista de pontos)
    public float speed = 5f; // velocidade do jogador

    private int posAtual = 0; // posição atual do jogador na rota
    private bool estaAndando = false; // controla e verifica se o jogador está se movendo

    void Start()
    {
        // se tiver posição salva, carrega ela e move o jogador até lá
        if (PlayerPrefs.HasKey("PosicaoSalva"))
        {
            posAtual = PlayerPrefs.GetInt("PosicaoSalva"); //armazena as "preferências" / posição do jogador
            transform.position = rota.pontosDaRota[posAtual].position;
        }
    }

    void Update()
    {
        // tecla r para rolar o dado
        if (Input.GetKeyDown(KeyCode.R) && !estaAndando)
        {
            RolarDado();
        }

        // tecla b para voltar ao início do tabuleiro
        if (Input.GetKeyDown(KeyCode.B) && !estaAndando)
        {
            VoltarParaInicio();
        }
    }

    public void RolarDado()
    {
        if (estaAndando) return; // se já estiver andando, não faz nada

        int valorDado = Random.Range(1, 5); // rola um dado de 4 lados de 1 a 4
        Debug.Log("Dado rolado: " + valorDado);
        StartCoroutine(Mover(valorDado)); // começa a mover o jogador
    }

    IEnumerator Mover(int passos)
    {
        estaAndando = true; // marca que o jogador está andando

        for (int i = 0; i < passos; i++)
        {
            int proximoIndex = posAtual + 1;

            // se passou do último ponto, para
            if (proximoIndex >= rota.pontosDaRota.Count)
                break;

            posAtual = proximoIndex;

            Transform destino = rota.pontosDaRota[posAtual];
            
            // move até o destino
            while (Vector3.Distance(transform.position, destino.position) > 0.1f)
            {
                transform.position = Vector3.MoveTowards(transform.position, destino.position, speed * Time.deltaTime);
                yield return null;
            }

            // se o ponto tiver a tag "Fase", salva a posição e troca de cena
            if (destino.CompareTag("Fase"))
            {
                PlayerPrefs.SetInt("PosicaoSalva", posAtual);
                SceneManager.LoadScene("Cena");
                yield break;
            }
        }

        estaAndando = false;
    }

    void VoltarParaInicio() //só para checagem se consegue voltar para poder gravar no começo certinho
    {
        // volta o jogador para a primeira posição
        posAtual = 0;
        transform.position = rota.pontosDaRota[0].position;
        PlayerPrefs.SetInt("PosicaoSalva", 0); // salva a posição inicial
        Debug.Log("Jogador voltou à casa inicial.");
    }
}

```

DebugNaTela

```csharp

using UnityEngine;
using TMPro; // necessário para usar o textmeshpro

public class DebugNaTela : MonoBehaviour
{
    public TextMeshProUGUI textoNaTela; // campo no inspector para mostrar o texto na tela
    string log = ""; // armazena a última mensagem de log

    void OnEnable()
    {
        // quando o script é ativado, pega as mensagens do log
        Application.logMessageReceived += (msg, stack, tipo) =>
        {
            log = msg; // guarda a última mensagem recebida
        };
    }

    void Update()
    {
        // mostra a mensagem na tela
        textoNaTela.text = log;
    }
}