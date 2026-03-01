=====================================
MEU PRIMEIRO AMBIENTE VR
=====================================

NOME COMPLETO: Marcio da Costa Oliveira

=====================================
DESCRIÇÃO DO PROJETO
=====================================

Este projeto consiste em um ambiente de Realidade Virtual desenvolvido em Unity 
6.3 LTS, representando uma sala de estudos simples e funcional. O objetivo é 
demonstrar a compreensão dos fundamentos de XR através da criação de um espaço 
navegável com objetos 3D posicionados de forma coerente.

O ambiente foi criado para funcionar com Meta Quest (Android), mas pode ser 
testado diretamente no Unity Editor usando teclado e mouse para navegação.

=====================================
AMBIENTE CRIADO
=====================================

Sala de Estudos composta por:
- Chão navegável (Plane 8x8 unidades)
- Mesa com tampo e 4 pés
- Cadeira com assento, encosto e 4 pernas
- Livro decorativo sobre a mesa
- Luminária (base cilíndrica, lâmpada e cúpula)
- Skybox com céu azul degradê

Total: 15 objetos 3D (requisito mínimo: 5 objetos)

=====================================
TECNOLOGIAS UTILIZADAS
=====================================

- Unity 6.3 LTS (6000.3.9f1)
- Meta XR SDK Core (com.meta.xr.sdk.core)
- Meta XR Interaction SDK (com.meta.xr.sdk.interaction)
- Meta XR Platform SDK (com.meta.xr.sdk.platform)
- Universal Render Pipeline (URP)
- Plataforma Target: Android (Meta Quest)
- XR Plugin Management com OpenXR
- Build Profile: Android XR

=====================================
COMO TESTAR NO UNITY EDITOR (PC)
=====================================

1. Abra o Unity Hub
2. Localize o projeto "MeuPrimeiroProjetoRV"
3. Clique para abrir (aguarde carregar)
4. Certifique-se que a cena "SampleScene" está aberta
5. Clique no botão Play (▶) no topo da tela do Unity
6. Use as teclas WASD para se mover pela cena
7. Use o mouse para olhar ao redor
8. Pressione ESC para sair do modo Play

=====================================
ESTRUTURA DO PROJETO
=====================================

MeuPrimeiroProjetoRV/
├── Assets/
│   ├── Materials/
│   │   ├── Mat_Gray.mat        (Mesa e cadeira - cinza)
│   │   ├── Mat_Green.mat       (Livro - verde)
│   │   ├── Mat_DarkGray.mat    (Base luminária - cinza escuro)
│   │   ├── Mat_Yellow.mat      (Lâmpada - amarelo)
│   │   ├── Mat_Floor.mat       (Chão - cinza claro)
│   │   └── Sky_Custom.mat      (Skybox procedural)
│   │
│   ├── Scenes/
│   │   └── SampleScene.unity   (Cena principal do projeto)
│   │
│   └── [Pastas padrão Unity e Meta XR SDK]
│
├── ProjectSettings/            (Configurações do projeto)
├── Packages/                   (Dependências e pacotes)
└── README.txt                  (Este arquivo)

=====================================
HIERARQUIA DA CENA
=====================================

SampleScene
├── Main Camera
├── Directional Light
├── Global Volume
│
├── _Environment
│   └── Floor (Plane 8x8)
│
├── _Objects
│   ├── Table_Top
│   ├── Table_Leg_BR (Back Right)
│   ├── Table_Leg_FL (Front Left)
│   ├── Table_Leg_BL (Back Left)
│   ├── Table_Leg_FR (Front Right)
│   ├── Chair_Seat
│   ├── Chair_Back
│   ├── Chair_Leg_FL
│   ├── Chair_Leg_FR
│   ├── Chair_Leg_BL
│   ├── Chair_Leg_BR
│   ├── Book
│   ├── Lamp_Base (Cylinder)
│   ├── Lamp_Bulb (Sphere)
│   └── Sphere (Lamp shade/cúpula)
│
├── _Lighting
│   (Configurações de iluminação)
│
└── _Player
    (Configurações de câmera/player)

=====================================
CONFIGURAÇÕES TÉCNICAS
=====================================

Build Settings:
- Platform: Android
- Texture Compression: ASTC
- Minimum API Level: Android 10 (API 29)

XR Plugin Management:
- OpenXR habilitado (PC e Android)
- Meta XR feature group ativo

Render Pipeline:
- Universal Render Pipeline (URP)
- Skybox Material: Sky_Custom (Procedural)

=====================================
PROCESSO DE CRIAÇÃO
=====================================

1. SETUP INICIAL (Dia 1):
   - Instalação do Unity 6.3 LTS via Unity Hub
   - Instalação e configuração do Meta XR SDK
   - Configuração dos Build Settings para Android XR
   - Configuração do XR Plugin Management com OpenXR

2. CRIAÇÃO DO AMBIENTE (Dia 1-2):
   - Organização da hierarquia em pastas lógicas (_Environment, _Objects, etc)
   - Criação do chão usando Plane com scale 8x8
   - Modelagem da mesa: 1 Cube para tampo + 4 Cubes para pés
   - Modelagem da cadeira: 1 Cube assento + 1 Cube encosto + 4 Cubes pernas
   - Adição de objetos decorativos: livro (Cube achatado) e luminária (Cylinder + Spheres)

3. MATERIAIS E VISUAL (Dia 2):
   - Criação de 6 materiais com cores diferentes
   - Aplicação de cores coerentes (cinza para móveis, verde para livro)
   - Criação de Skybox procedural com céu azul degradê
   - Configuração de iluminação ambiente

4. ORGANIZAÇÃO FINAL (Dia 2):
   - Padronização de nomenclatura de todos os objetos
   - Verificação de hierarquia e estrutura de pastas
   - Testes de navegação no Unity Editor
   - Documentação do projeto

=====================================
DESAFIOS ENCONTRADOS E SOLUÇÕES
=====================================

1. POSICIONAMENTO E ENCAIXE DOS OBJETOS:
   Desafio: Fazer os pés da mesa e cadeira encostarem corretamente 
   nos tampos, mantendo proporções realistas.
   
   Solução: Ajuste manual e iterativo das coordenadas Transform 
   (Position e Scale) de cada componente. Uso da tecla F para focar 
   objetos individuais e verificar alinhamento.

2. PROPORÇÕES E ESCALA:
   Desafio: Objetos muito grandes ou muito pequenos em relação uns 
   aos outros, quebrando a sensação de realismo.
   
   Solução: Definição de uma unidade de referência (tampo da mesa) 
   e ajuste proporcional de todos os outros objetos. Múltiplos testes 
   visuais até atingir proporções satisfatórias.

3. APLICAÇÃO DE MATERIAIS:
   Desafio: Garantir que cada parte dos objetos compostos (mesa com 
   5 partes, cadeira com 6 partes) recebesse o material correto.
   
   Solução: Criação de materiais organizados na pasta Materials e 
   aplicação individual por drag-and-drop na Scene View, verificando 
   visualmente cada objeto.

4. CONFIGURAÇÃO DO SKYBOX:
   Desafio: Skybox não aparecia na Scene View após criação do material.
   
   Solução: Aplicação do material Sky_Custom através da janela 
   Lighting (Window → Rendering → Lighting) na seção Environment → 
   Skybox Material. Configuração do shader como Skybox/Procedural.

=====================================
APRENDIZADOS
=====================================

- Configuração completa de um projeto Unity para VR/XR
- Instalação e uso do Meta XR SDK
- Criação de ambientes 3D usando primitivos geométricos
- Sistema de materiais e cores do Unity
- Organização hierárquica de projetos complexos
- Importância de nomenclatura clara e padronizada
- Conceitos de Transform (Position, Rotation, Scale)
- Configuração de Skybox procedural
- Build Settings para plataforma Android/Meta Quest
- XR Plugin Management e OpenXR

=====================================
MELHORIAS FUTURAS
=====================================

- Adicionar mais objetos decorativos (quadros na parede, prateleira com livros)
- Implementar sistema de teleporte para navegação VR
- Adicionar interatividade (portas que abrem, gavetas, objetos manipuláveis)
- Melhorar iluminação com luzes pontuais adicionais
- Aplicar texturas realistas nos materiais (madeira, tecido)
- Criar animações simples para objetos
- Adicionar sons ambiente
- Otimizar para melhor performance no Meta Quest

=====================================
OBSERVAÇÕES FINAIS
=====================================

O projeto atende todos os requisitos especificados:
✓ Configuração técnica completa (Meta XR SDK, Build Settings, XR Plugin)
✓ Mais de 5 objetos 3D (15 objetos criados - 300% do requisito mínimo)
✓ Chão navegável configurado e testado
✓ Skybox criado, configurado e funcionando
✓ Hierarquia organizada com nomenclatura clara e consistente
✓ Projeto limpo e bem estruturado

O ambiente representa uma sala de estudos simples, funcional e reconhecível,
adequada para demonstrar os conceitos fundamentais de desenvolvimento XR
aprendidos durante o curso.

=====================================
REQUISITOS MÍNIMOS PARA EXECUÇÃO
=====================================

- Unity Hub instalado
- Unity 6.3 LTS (6000.3.9f1) ou superior
- Meta XR SDK instalado
- Sistema Operacional: Windows 10/11, macOS, ou Linux
- RAM: 8GB mínimo (16GB recomendado)
- Placa de vídeo compatível com OpenGL 4.5+

Para teste em Meta Quest:
- Meta Quest 2, Pro, ou 3
- Cabo USB-C ou conexão wireless configurada
- Developer Mode habilitado no dispositivo

=====================================
DATA DE CONCLUSÃO: 28/02/2026
CURSO: Residência em TIC 29 - Web 3.0
PROJETO: Meu Primeiro Ambiente VR
=====================================