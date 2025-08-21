💈 BarberVibe - Sistema de Agendamentos para Barbearias
<div align="center">
<img width="1913" height="996" alt="tela1" src="https://github.com/user-attachments/assets/b9910b82-98ad-4dfe-99ab-074b52b741e5" />

🚀 Sistema moderno e intuitivo para gerenciar agendamentos de barbearias
📋 Funcionalidades • 🛠️ Instalação • 🎯 Como Usar • 📸 Screenshots • 🤝 Contribuição
</div>

🌟 Visão Geral
O BarberVibe é um sistema completo de agendamentos desenvolvido especialmente para barbearias modernas. Com uma interface intuitiva e recursos avançados, facilita a gestão diária dos compromissos e melhora a experiência dos clientes.
✨ Por que escolher o BarberVibe?

🎨 Interface Moderna: Design limpo e profissional
📱 Responsivo: Funciona perfeitamente em qualquer dispositivo
⚡ Rápido e Eficiente: Agendamentos em poucos cliques
🔍 Busca Inteligente: Encontre clientes instantaneamente
📅 Calendário Visual: Seleção de datas intuitiva
💰 100% Gratuito: Open source e sem custos


🚀 Funcionalidades
📅 Novo Agendamento

✅ Seleção visual de data (calendário)
✅ Horários organizados em botões clicáveis
✅ Lista de serviços pré-definida
✅ Validação automática de conflitos
✅ Feedback visual instantâneo

👀 Visualização de Agendamentos

✅ Por data específica ou todos os agendamentos
✅ Interface expansível para detalhes
✅ Organização por barbeiro
✅ Informações completas do cliente

🔍 Busca de Clientes

✅ Busca por nome (parcial ou completo)
✅ Histórico completo do cliente
✅ Visualização de todos os agendamentos

❌ Cancelamento

✅ Cancelamento com um clique
✅ Confirmação de segurança
✅ Atualização automática da agenda


🛠️ Instalação
📋 Pré-requisitos
bashPython 3.8 ou superior
pip (gerenciador de pacotes do Python)
⚡ Instalação Rápida

Clone o repositório

```bash
git clone https://github.com/seu-usuario/barbervibe.git
cd barbervibe
```

Instale as dependências

```bash
pip install streamlit
```
Execute o aplicativo

```bash
streamlit run barbervibe.py
```
Acesse no navegador

http://localhost:8501

🎯 Como Usar
🆕 Primeiro Uso

Inicie o sistema com streamlit run barbervibe.py
Acesse http://localhost:8501 no seu navegador
Comece criando seus primeiros agendamentos!

📱 Interface Principal
💈 BarberVibe - Sistema de Agendamentos
│
├── 📅 Novo Agendamento
│   ├── Escolher barbeiro
│   ├── Selecionar data no calendário
│   ├── Escolher horário disponível
│   └── Confirmar agendamento
│
├── 👀 Ver Agendamentos
│   ├── Por data específica
│   └── Todos os agendamentos
│
├── 🔍 Buscar Cliente
│   └── Pesquisar por nome
│
└── ❌ Cancelar Agendamento
    └── Cancelar com confirmação

📸 Screenshots
<div align="center">
🏠 Tela Principal
Interface limpa e moderna com navegação intuitiva
    
<img width="1914" height="988" alt="tela2" src="https://github.com/user-attachments/assets/03d769d2-9752-4815-b70c-71762ac4200f" />

📅 Agendamento
Seleção de data visual e horários organizados

<img width="1914" height="984" alt="tela3" src="https://github.com/user-attachments/assets/3868f337-c2c6-46e6-bc90-966b7f905184" />

📋 Visualização
Lista completa de agendamentos com detalhes

<img width="1913" height="990" alt="tela4" src="https://github.com/user-attachments/assets/2f61eb82-ca4f-4a93-8b5c-9d4394bbc9ca" />

</div>

📂 Estrutura do Projeto
barbervibe/
│
├── 📄 barbervibe.py          # Interface principal Streamlit
├── 📄 agendamento.py         # Lógica de negócio e dados
├── 📄 README.md              # Documentação
└── 📄 requirements.txt       # Dependências (opcional)

⚙️ Configuração
🕐 Horários de Funcionamento
Edite no arquivo agendamento.py:
pythonHORARIOS_DISPONIVEIS = [
    "08:00", "08:30", "09:00", "09:30", "10:00", "10:30",
    "11:00", "11:30", "14:00", "14:30", "15:00", "15:30",
    "16:00", "16:30", "17:00", "17:30", "18:00"
]
✂️ Serviços Oferecidos
pythonSERVICOS = [
    "Corte Simples",
    "Corte + Barba",
    "Apenas Barba",
    "Corte + Barba + Bigode",
    "Tratamento Capilar"
]
👨‍💼 Barbeiros
pythonbarbeiros = ["Carlos", "Rafael", "João"]

🔮 Próximas Funcionalidades

 💾 Persistência de dados (banco de dados)
 📧 Notificações por email
 📱 App mobile nativo
 💳 Sistema de pagamentos
 📊 Relatórios e analytics
 🔐 Sistema de autenticação
 🎨 Temas personalizáveis
 📲 Lembretes por WhatsApp


🤝 Contribuição
Contribuições são sempre bem-vindas! 🎉
📝 Como Contribuir

Fork o projeto
Crie uma branch para sua feature (git checkout -b feature/AmazingFeature)
Commit suas mudanças (git commit -m 'Add some AmazingFeature')
Push para a branch (git push origin feature/AmazingFeature)
Abra um Pull Request

🐛 Reportar Bugs
Encontrou um bug? Abra uma issue com:

📝 Descrição detalhada
🖥️ Sistema operacional
🐍 Versão do Python
📸 Screenshots (se aplicável)


📄 Licença
Este projeto está sob a licença MIT. Veja o arquivo LICENSE para mais detalhes.

👨‍💻 Autor
Seu Nome

🌐 Website: seusite.com
📧 Email: marcelotorres1982@gmail.com
💼 LinkedIn: https://www.linkedin.com/in/marcelo-t-554b8045/
🐙 GitHub: https://github.com/marcelotorres1982


🙏 Agradecimentos

🎨 Streamlit pela framework incrível
💡 Comunidade Python pelo suporte
✂️ Barbeiros que inspiraram este projeto
🚀 Você por usar o BarberVibe!


<div align="center">
⭐ Se este projeto te ajudou, considere dar uma estrela!
Feito com ❤️ e muito ☕ por [Seu Nome]

</div>

📞 Suporte
Precisa de ajuda? Entre em contato:

💬 Issues: GitHub Issues
📧 Email: marcelotorres1982@gmail.com
💭 Discussões: GitHub Discussions


© 2025 BarberVibe. Todos os direitos reservados.
