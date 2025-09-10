```csharp
public class MenuControl : MonoBehaviour
{
    public bool menuOpen = false;
    public GameObject menu;

    public float soundVolume;
    public float musicVolume;
    public Slider sound;
    public Slider music;

    public AudioSource musicSource;


    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        sound.maxValue = 1.0f;
        sound.minValue = 0.0f;

        music.maxValue = 1.0f;
        music.minValue = 0.0f;

        musicSource = (AudioSource)GetComponent("AudioSource");
    }

    // Update is called once per frame
    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Q))
        {
            if (menuOpen)
            {
                menuOpen = false;
                
            }
            else
            {
                menuOpen = true;
            }
            menu.SetActive(menuOpen);
        }

        if (menuOpen)
        {
            AudioListener.volume = sound.value;
            musicSource.volume = music.value;
        }
    }
}
```
Coloca os valores máximos e mínimos dos sliders de volume para que correspondam com a variável controladora.
Quando a tecla 'Q' for pressionada, abre ou fecha o menu habilitando e desabilitando o GameObject associado a ele. Enquanto o menu estiver aberto, atualiza os volumes da música e de todos os sons (pelo componente AudioListener ligado à câmera).