# 🏛️ Sistema de Denúncias - Distrito Federal

Sistema web moderno para gerenciamento de denúncias administrativas do Distrito Federal.

## 📋 Sobre o Projeto

Este é um sistema completo de denúncias que permite aos cidadãos reportar problemas em suas regiões administrativas e aos administradores gerenciar essas denúncias de forma eficiente.

## ✨ Funcionalidades

### 👤 Usuário Comum
- ✅ Cadastro e login no sistema
- 📝 Criar novas denúncias
- 📊 Visualizar suas denúncias
- 👤 Editar perfil pessoal

### 🏛️ Administrador Regional
- 📋 Visualizar denúncias da sua região
- 💬 Responder e atualizar denúncias
- ⚙️ Gerenciar informações da região

### 🔐 Superadministrador
- 👥 Gerenciar todos os usuários
- 🏛️ Gerenciar regiões administrativas
- 📊 Acesso total a todas as denúncias
- ⚙️ Controle completo do sistema

## 📁 Estrutura do Projeto

```
projeto web 2.0/
├── index.html                  # Página de login
├── cadastro_usuarios.html      # Cadastro de novos usuários
├── home_comum.html            # Dashboard do usuário comum
├── home_admin.html            # Dashboard do administrador
├── home_superadmin.html       # Dashboard do superadmin
├── cadastro_denuncia.html     # Formulário de nova denúncia
├── lista_denuncias.html       # Listagem de denúncias
├── editar_denuncia.html       # Edição de denúncia
├── listar_usuarios.html       # Listagem de usuários
├── editar_usuario.html        # Edição de usuário
├── listar_regioes.html        # Listagem de regiões
├── editar_regiao.html         # Edição de região
├── styles.css                 # Estilos principais
└── README.md                  # Documentação
```

## 🎨 Design

O frontend foi desenvolvido com:
- **Design Moderno**: Interface limpa e profissional
- **Responsivo**: Funciona em desktop, tablet e mobile
- **Acessível**: Cores contrastantes e navegação intuitiva
- **Animações**: Transições suaves para melhor UX
- **Feedback Visual**: Mensagens claras de sucesso/erro

### Paleta de Cores
- **Primary**: #2563eb (Azul)
- **Success**: #10b981 (Verde)
- **Danger**: #ef4444 (Vermelho)
- **Warning**: #f59e0b (Laranja)

## 🚀 Como Usar

1. **Acesse a página de login** (`index.html`)
2. **Faça login** com suas credenciais ou **crie uma conta**
3. **Navegue** pelas funcionalidades conforme seu tipo de usuário

## 🌐 Regiões Administrativas Suportadas

O sistema suporta todas as 33 regiões administrativas do DF:
- Águas Claras, Arniqueiras, Brazlândia, Candangolândia
- Ceilândia, Cruzeiro, Fercal, Gama, Guará, Itapoã
- Jardim Botânico, Lago Norte, Lago Sul, Mangueiral
- Núcleo Bandeirante, Park Way, Paranoá, Planaltina
- Recanto das Emas, Riacho Fundo I e II, Samambaia
- Santa Maria, São Sebastião, SCIA/Estrutural, SIA
- Sobradinho I e II, Sol Nascente/Pôr do Sol
- Sudoeste/Octogonal, Taguatinga, Varjão, Vicente Pires

## 📱 Tipos de Denúncias

- 🚨 Problemas de Segurança
- 🏥 Saúde Pública
- 🏗️ Infraestrutura Urbana
- 🌳 Meio Ambiente
- 🚌 Transporte e Mobilidade
- 🏛️ Serviços Públicos
- ⚠️ Violência ou Criminalidade
- 💼 Corrupção / Irregularidades Administrativas
- 📋 Outros

## 🔒 Segurança

- Autenticação baseada em sessões
- Validação de formulários no frontend
- Senhas protegidas (backend deve implementar hash)
- Controle de acesso por tipo de usuário

## 💻 Tecnologias

- **HTML5**: Estrutura semântica
- **CSS3**: Estilização moderna com variáveis CSS
- **JavaScript (Vanilla)**: Lógica e interação
- **Fetch API**: Comunicação com backend
- **FormData**: Upload de arquivos

## 📝 Notas de Desenvolvimento

### Formatação Automática
O sistema inclui formatação automática para:
- CPF: 000.000.000-00
- CEP: 00000-000
- Telefone: (00) 00000-0000

### Validações
- Campos obrigatórios marcados com *
- Validação de email
- Senha mínima de 6 caracteres
- Confirmação antes de excluir

### UX/UI
- Estados de loading nos botões
- Feedback visual em todas as ações
- Navegação intuitiva
- Breadcrumbs e botões de voltar
- Cards informativos
- Badges de status coloridos

## 🔗 API Endpoints Esperados

O frontend espera os seguintes endpoints no backend:

### Autenticação
- `POST /auth/login` - Login
- `POST /auth/logout` - Logout
- `GET /auth/me` - Dados do usuário logado

### Usuários
- `GET /api/users` - Listar usuários
- `GET /api/users/:id` - Buscar usuário
- `POST /api/users` - Criar usuário
- `PUT /api/users/:id` - Atualizar usuário
- `DELETE /api/users/:id` - Deletar usuário

### Denúncias
- `GET /api/denuncias` - Listar denúncias (com filtros)
- `GET /api/denuncias/:id` - Buscar denúncia
- `POST /api/denuncias` - Criar denúncia (FormData)
- `PUT /api/denuncias/:id` - Atualizar denúncia
- `DELETE /api/denuncias/:id` - Deletar denúncia

### Regiões
- `GET /api/regioes` - Listar regiões
- `GET /api/regioes/:id` - Buscar região
- `PUT /api/regioes/:id` - Atualizar região

## 🎯 Melhorias Futuras

- [ ] Sistema de notificações em tempo real
- [ ] Dashboard com gráficos e estatísticas
- [ ] Exportação de relatórios
- [ ] Sistema de comentários nas denúncias
- [ ] Upload múltiplo de imagens
- [ ] Mapa com localização das denúncias
- [ ] Sistema de avaliação das resoluções
- [ ] Dark mode

## 📄 Licença

Este projeto foi desenvolvido para fins educacionais/administrativos.

## 👨‍💻 Desenvolvedor

Frontend desenvolvido com ❤️ para o sistema de denúncias do DF.

---

**Versão**: 1.0.0  
**Data**: Novembro 2025

