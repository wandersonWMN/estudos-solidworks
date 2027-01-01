# Estudos de SolidWorks

Repositório de estudos de SolidWorks aplicados a projetos mecânicos e industriais: peças, montagens, desenho técnico, chapa metálica e estruturas soldadas.

## Cursos completos
- MySolidWorks (oficial da Dassault Systèmes, biblioteca de lições e trilhas de aprendizagem gratuita): https://my.solidworks.com/pt-br/training
- Curso de SolidWorks (Pensar Cursos, em português, matrícula e conteúdo gratuitos; certificado opcional pago): https://www.pensarcursos.com.br/curso/solidworks
- SOLIDWORKS 3D Modelling, Assemblies and Drawings (EDWartens, em inglês, gratuito, 14 módulos; certificado opcional pago): https://edwartens.com/free/solidworks-3d-modelling
- SolidWorks Essentials for Complete Beginners (SourceCAD, em inglês, gratuito para iniciantes): https://sourcecad.com/courses/solidworks-essentials-course

## Licença de estudante
Verificar a licença SOLIDWORKS para estudantes no site oficial: estudantes verificados podem ter acesso gratuito por um ano à versão Design Standard.

## Roteiro de estudo
- [ ] Interface, unidades e configurações
- [ ] Esboços: linhas, círculos, relações e cotas
- [ ] Modelagem de peças: extrusão, corte, revolução, filetes e chanfros
- [ ] Padrões, espelhamento e configurações
- [ ] Montagens: posicionamentos e vista explodida
- [ ] Detalhamento: vistas, cortes, cotas e lista de materiais
- [ ] Chapa metálica: dobra, flange e planificação
- [ ] Estruturas soldadas (weldments) com tubo quadrado
- [ ] Propriedades de massa: peso e centro de massa
- [ ] Preparação para a certificação CSWA

## Projeto prático
Modelar um suporte de prateleira invisível fictício: tubo quadrado, chapa dobrada, montagem, desenho técnico com cotas e lista de materiais, calculando o peso total da peça.

## Biblioteca de modelos 3D
- GrabCAD Library (maior biblioteca da comunidade, modelos gratuitos para uso pessoal em .SLDPRT, .SLDASM e STEP): https://grabcad.com/library
- 3DContentCentral (biblioteca oficial da Dassault Systèmes, modelos de fornecedores e usuários, com download em formato SOLIDWORKS): https://www.3dcontentcentral.com
- MySolidWorks CAD Models (modelos na comunidade oficial do SOLIDWORKS): https://my.solidworks.com/cadmodels/search?source=3dcc
- TraceParts (componentes industriais de fabricantes: parafusos, rolamentos, perfis e peças normalizadas): https://www.traceparts.com
- McMaster-Carr (ferragens e componentes reais de catálogo com modelo CAD em STEP e SOLIDWORKS): https://www.mcmaster.com

Antes de usar um modelo baixado em projeto de produção ou venda, conferir as medidas, as tolerâncias e os termos de uso do autor ou fornecedor.

## Anotações
As anotações de cada aula e os arquivos de exercício ficam neste repositório.


## CAMotics — simulador CNC gratuito (salvo em 19/12/2026)

- CAMotics (https://github.com/CauldronDevelopmentLLC/CAMotics): simulador gratuito e de código aberto (licença GPL) de usinagem CNC, tipo um Vericut gratuito.
- Abre o G-code e mostra em 3D a ferramenta tirando material do bloco.
- Simula fresa reta, esférica, cônica e outros formatos; mostra o caminho da ferramenta.
- Permite editar o G-code e a tabela de ferramentas; exporta a peça usinada em STL.
- Roda em Windows, Mac e Linux.
- Limites: só 3 eixos, sem torno e sem 5 eixos; não detecta colisão com porta-ferramenta ou fixação.
- Versão atual 1.2.0, de 2019.
- Serve para conferir o programa antes de usinar, mas não substitui a conferência na máquina nem os cuidados de segurança.


## Novidades salvas em 20/12/2026

- **SolidCraft** — https://github.com/tangency-labs/solidcraft — CAD 3D paramétrico gratuito e de código aberto (licença MIT ou Apache-2.0), ativo e com muitas estrelas, para Windows, Mac, Linux e também no navegador sem instalar. Serve para estudar modelagem de peças, montagens, desenho técnico com cotas e lista de materiais, e principalmente chapa metálica: flange, dobra, planificação (unfold) e exportação do planificado em DXF. Também abre e exporta STEP e STL, útil para ligar SolidWorks, chapa dobrada e impressora 3D. Atenção: é um programa independente, não é SolidWorks nem ligado a outro fabricante de CAD, e é fornecido "como está", sem garantia; por enquanto é só para estudar/testar com peça fictícia, conferir medidas e fator K na peça real antes de fabricar qualquer coisa e nunca usar dados internos da empresa nele.


## BenchUp — SketchUp gratuito para marcenaria (salvo em 21/12/2026)

O BenchUp é um programa gratuito e de código aberto (licença MIT) de modelagem 3D no estilo SketchUp, focado em marcenaria e móveis. Roda direto no navegador, sem instalar, e também tem instalador para Windows, Mac e Linux. Faz medir, cotar, lista de corte, estimativa de custo e importa arquivo .skp do SketchUp.

Ressalvas: é projeto novo, focado em marcenaria e móveis, não é um SketchUp completo para qualquer uso. A importação do .skp traz a geometria, mas pode não abrir tudo; textura e cena ficam de fora. No computador de casa, que já está com a CPU no limite, a versão do navegador pode pesar; testar com calma. Nada foi instalado.

- Projeto oficial: https://github.com/zerobuck3d/benchup
- Para testar no navegador: abrir a página do projeto e clicar no botão "Try BenchUp in your browser".
- Para baixar o instalador do Windows: na página do projeto, clicar em "Download for Windows x64" ou abrir a aba Releases e baixar o arquivo de instalação.


## NanoEls — torno manual virando CNC (salvo em 30/12/2026)

Projeto gratuito e de código aberto (licença MIT) que transforma torno manual em algo perto de CNC: motor de passo no fuso, encoder no eixo e plaquinha com tela. Você escolhe o passo na tela e ele faz rosca automática, até de várias entradas, desbaste em várias passadas, faceamento e cone, com limite de curso — sem trocar engrenagem a cada rosca.

- Projeto oficial: https://github.com/kachurovskiy/nanoels
- O programa é grátis, mas as peças custam: na versão mais simples, o projeto estima uns 90 euros de hardware (motor de passo Nema 23 com driver, encoder, Arduino Nano ou ESP32, tela e peças impressas em 3D).
- Você mesmo monta a eletrônica e adapta o motor no torno; o projeto traz lista de peças, arquivos da placa e passo a passo, tudo em inglês.
- É projeto de hobby, sem garantia: montar errado pode danificar o equipamento e causar acidente. Não é CNC industrial.
- Para baixar o projeto oficial: abrir o link, clicar no botão verde Code → Download ZIP → extrair → abrir a pasta e ler o README.


## Novidades salvas em 01/01/2027

### Maiyulao CAD — ler, medir e conferir desenhos DWG/DXF com IA
- Projeto: maiyulao-collective/maiyulao-cad — https://github.com/maiyulao-collective/maiyulao-cad
- O que é: ferramenta gratuita e de código aberto (AGPL-3.0) que funciona localmente, sem precisar do AutoCAD, para ler, desenhar e medir arquivos DWG/DXF, levantar quantidades (contagem de blocos, comprimentos e áreas em CSV/JSON), conferir cotas e diferenças entre revisões e converter DWG em PDF pesquisável. Também pode ser ligada a um agente de IA para ler o desenho pelos números reais, e não por foto da tela.
- Por que é útil para você: ajuda a estudar desenhos mecânicos, conferir medidas e levantar quantidades para custos, combinando com o SolidCraft e a planificação de chapa já salvos aqui.
- Ressalvas: só estudar por enquanto, nada foi instalado. É um projeto novo e que muda rápido; confira sempre unidade e escala do desenho e revise manualmente quantidades importantes antes de usar para compra ou fabricação. Usar com agente de IA pode exigir conta/plano/chave com custo. Nunca use desenho interno da empresa sem autorização.
