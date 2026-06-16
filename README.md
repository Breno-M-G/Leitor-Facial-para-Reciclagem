# ♻️ Totem de Reciclagem Sustentável com Leitor Facial

Projeto de Extensão (PEI) focado em gamificar a coleta seletiva através de reconhecimento biometral. O sistema identifica o usuário na hora do descarte e atribui pontos de reciclagem automaticamente.

✨ **Diferencial:** Este projeto foi projetado para rodar 100% na nuvem. **Você não precisa instalar Python, bibliotecas ou clonar nada no seu computador local para testar!**

# 📚 Relatório de Prática de Extensão Interdisciplinar (PEI)

### 1. Introdução e Expectativas

. Apresentação: **Alan Pathelly, Breno Goularte, Higor Messias, Luiz Sergio,
Ronaldo Rissari, Davi Rodrigues, Maikon Cesar**
alunos do curso de Análise e Desenvolvimento de Sistemas da Multivix, apresentam este projeto  que visa unir tecnologia e sustentabilidade através da inovação.

. Expectativas: Inicialmente, esperava-se que o uso de reconhecimento facial pudesse gamificar a reciclagem, tornando o processo mais atraente para a comunidade local.

### 2. Diagnóstico da Situação-Problema
   
. O Problema: Identificamos que a falta de engajamento na separação de resíduos ocorre devido à falta de incentivos claros.

. Pergunta-chave: Como a tecnologia de reconhecimento facial pode ser usada para identificar usuários e validar o descarte correto de materiais recicláveis em pontos de coleta?

### 3. Objetivos

. **Geral:** Desenvolver uma interface tecnológica que identifique o cidadão e registre sua contribuição para o meio ambiente.

. **Específicos:** Integrar o conhecimento de Programação e Visão Computacional para promover o desenvolvimento sustentável regional.

### 4. Metodologia (Plano de Ação)

De acordo com o manual, o plano de ação seguiu estas etapas:

. **O que foi feito:** Desenvolvimento de um sistema de leitura facial integrado a um banco de dados de reciclagem.

. **Por que foi feito:** Para criar um sistema de "recompensa" ou identificação que estimule a economia circular local.

. **Onde e Quando:** O protótipo foi planejado e testado entre as semanas 1 e 16 do semestre letivo de 2026.

. **Como:** Favor se atentar a sessão `Tecnologias Utilizadas` para informações mais detalhadas.

### 5. Relato de Experiência e Impacto Social

. Reflexão: O desenvolvimento deste projeto permitiu aplicar na prática conceitos de Banco de Dados, POO, e programação web. aproximando a academia das necessidades reais da população.

. Impacto: A solução propõe uma forma inovadora de monitorar a reciclagem, podendo ser utilizada por prefeituras ou empresas de gestão de resíduos para gerar benefícios sociais e ambientais.

### 6. Considerações Finais

. O projeto atingiu o objetivo de criar uma prova de conceito funcional. Como sugestão para trabalhos futuros, pretende-se integrar o sistema a um aplicativo móvel para que o usuário acompanhe sua "pontuação verde" em tempo real.

## 🚀 Tecnologias Utilizadas
* **Backend:** Python e Flask (Monolito)
* **Inteligência Artificial:** `dlib` e `face_recognition` (Mapeamento de 68 pontos faciais)
* **Processamento de Imagem:** Pillow (PIL) para sanitização de perfis de cor e remoção de transparências Alpha.
* **Banco de Dados:** SQLite3 (Nativo)
* **Frontend:** HTML5, CSS3, Vanilla JS (Com ajuste dinâmico de canvas para acesso nativo a câmeras mobile sem distorção).

## ☁️ Como testar agora mesmo (Zero Instalação)

Utilizando o GitHub Codespaces, você sobe o servidor Linux e a Inteligência Artificial diretamente pelo seu navegador:

1. No topo desta página do repositório, clique no botão verde **`<> Code`**.
2. Mude para a aba **`Codespaces`** e clique em **`Create codespace on main`**.
3. O GitHub abrirá um ambiente VS Code completo no seu navegador. Aguarde alguns segundos até o terminal carregar na parte inferior.
4. No terminal, crie a "bolha" de isolamento e instale as dependências (o servidor Linux fará a compilação do motor de IA automaticamente):
   ```bash
   python -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
