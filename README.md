# 🏭 Sistema IAS Manufatura - Dashboard Web

Uma aplicação web moderna e responsiva para análise de dados de observações de segurança em manufatura.

## ✨ Características

- ✅ **Interface Moderna**: Design limpo e intuitivo
- ✅ **Responsivo**: Funciona em desktop, tablet e mobile
- ✅ **Sem Dependências Backend**: Funciona 100% no navegador
- ✅ **Upload de CSV**: Carregue seus dados facilmente
- ✅ **Filtros Avançados**: Filtre por unidade, turno, área, período e mais
- ✅ **Gráficos Interativos**: Visualize dados com Chart.js
- ✅ **Análises Avançadas**: Rankings, heatmaps e insights
- ✅ **Exportação de Dados**: Exporte em CSV
- ✅ **Relatórios**: Gere relatórios em TXT

## 🚀 Como Usar

### Opção 1: Abrir Diretamente no Navegador

1. Abra o arquivo `index.html` diretamente no seu navegador
2. Clique em "Selecione o arquivo CSV" na barra lateral
3. Escolha seu arquivo CSV com separador `;`
4. Pronto! Os dados serão carregados e processados

### Opção 2: Usar um Servidor Web Local

#### Windows:
```bash
# Abra o prompt de comando na pasta do arquivo
cd caminho\para\pasta
python -m http.server 8000
# Acesse: http://localhost:8000
```

#### Mac/Linux:
```bash
# Abra o terminal na pasta do arquivo
cd caminho/para/pasta
python3 -m http.server 8000
# Acesse: http://localhost:8000
```

### Opção 3: Usar com Python (Recomendado)

```bash
# Navegue até a pasta
cd /home/ubuntu

# Inicie o servidor
python3 -m http.server 8000

# Abra no navegador
# http://localhost:8000
```

## 📋 Formato do Arquivo CSV

O arquivo CSV deve ter as seguintes colunas (separadas por `;`):

| Coluna | Descrição | Exemplo |
|--------|-----------|---------|
| ID da Observação | Identificador único | OBS001 |
| Unidade | Nome da unidade | Unidade A |
| Data da Observação | Data no formato DD/MM/YYYY | 13/01/2026 |
| Turno | Turno de trabalho | Manhã |
| Vínculo | Tipo de vínculo | KOFBR |
| Área Observada | Área de trabalho | Produção |
| Pessoas Observadas | Número de pessoas | 10 |
| Pessoas Inseguras | Número de pessoas inseguras | 2 |
| EPI não utilizado | Descrição | Não utilizou capacete |
| Precursor SIF | Descrição | Não seguiu procedimento |
| Crenças e Sentimentos | Descrição | Pressa |
| Criticidade | Nível de criticidade | Alta |

### Exemplo de Arquivo CSV:

```csv
ID da Observação;Unidade;Data da Observação;Turno;Vínculo;Área Observada;Pessoas Observadas;Pessoas Inseguras;EPI não utilizado;Precursor SIF;Crenças e Sentimentos;Criticidade
OBS001;Unidade A;13/01/2026;Manhã;KOFBR;Produção;10;2;Capacete;Não seguiu;Pressa;Alta
OBS002;Unidade B;13/01/2026;Tarde;Terceiro;Montagem;8;1;Luva;Falta de atenção;Cansaço;Média
OBS003;Unidade A;12/01/2026;Noite;KOFBR;Produção;15;0;;;Sem Desvio;Sem Desvio
```

## 📊 Funcionalidades

### 1. Dashboard (Aba 1)
Visualize 4 gráficos principais:
- **Top 10 Unidades**: Unidades com mais observações
- **Distribuição por Turno**: Gráfico de pizza com turnos
- **Top 10 Áreas**: Áreas com mais observações
- **Distribuição de Criticidade**: Níveis de criticidade

### 2. Dados (Aba 2)
- Tabela completa com todos os registros
- **Download CSV**: Exporte os dados filtrados
- Scroll horizontal para visualizar todas as colunas

### 3. Análises Avançadas (Aba 3)
- **TOP 3 Áreas Mais Críticas**: Áreas com maior taxa de insegurança
- **TOP 3 Áreas com Melhor Desempenho**: Áreas com menor taxa
- Heatmap de observações (Unidade x Turno)

### 4. Relatórios (Aba 4)
- **Gerar Relatório TXT**: Exporte KPIs em arquivo de texto
- Funcionalidade HTML em desenvolvimento

## 🎯 KPIs Principais

O dashboard exibe automaticamente:
- **📋 Total de Observações**: Quantidade total de registros
- **👥 Pessoas Observadas**: Total de pessoas observadas
- **⚠️ Pessoas Inseguras**: Total de pessoas com comportamento inseguro
- **📈 Taxa de Insegurança**: Percentual de pessoas inseguras

## 🔍 Filtros Disponíveis

- **Unidade**: Selecione uma unidade específica
- **Turno**: Filtre por turno de trabalho
- **Vínculo**: KOFBR ou Terceiro
- **Área Observada**: Filtre por área
- **Criticidade**: Alta, Média, Baixa ou Sem Desvio
- **Período**: Selecione data inicial e final
- **Busca de Texto**: Procure por qualquer texto nos dados

## 💡 Dicas de Uso

1. **Filtros Rápidos**: Use os filtros na barra lateral para análises específicas
2. **Exportação**: Sempre exporte os dados antes de compartilhar análises
3. **Gráficos Interativos**: Passe o mouse sobre os gráficos para ver detalhes
4. **Busca de Texto**: Use a busca para encontrar registros específicos rapidamente
5. **Responsivo**: A página se adapta automaticamente a diferentes tamanhos de tela

## 🛠️ Requisitos Técnicos

- **Navegador Moderno**: Chrome, Firefox, Safari, Edge (versão recente)
- **JavaScript Habilitado**: Necessário para funcionar
- **Conexão com Internet**: Para carregar bibliotecas externas (Chart.js, PapaParse)

## 📦 Bibliotecas Utilizadas

- **Chart.js 4.4.0**: Para criar gráficos interativos
- **PapaParse 5.4.1**: Para fazer parsing de arquivos CSV
- **HTML5 + CSS3 + JavaScript Vanilla**: Sem frameworks pesados

## 🌐 Compatibilidade

| Navegador | Versão | Status |
|-----------|--------|--------|
| Chrome | 90+ | ✅ Completo |
| Firefox | 88+ | ✅ Completo |
| Safari | 14+ | ✅ Completo |
| Edge | 90+ | ✅ Completo |

## 📱 Responsividade

- ✅ Desktop (1920x1080 e maiores)
- ✅ Tablet (768px - 1024px)
- ✅ Mobile (até 480px)

## ⚠️ Limitações

- Máximo de ~10.000 registros para melhor performance
- Exportação Excel requer programa externo (use CSV e abra no Excel)
- Relatório HTML em desenvolvimento

## 🔒 Segurança

- ✅ Todos os dados são processados localmente no navegador
- ✅ Nenhum dado é enviado para servidores externos
- ✅ Arquivo CSV não é armazenado permanentemente

## 📞 Suporte

Para problemas ou dúvidas:

1. **Verifique o formato do CSV**
   - Separador deve ser `;` (ponto e vírgula)
   - Encoding deve ser UTF-8
   - Colunas devem corresponder aos nomes esperados

2. **Verifique o navegador**
   - Use um navegador moderno
   - Limpe o cache se tiver problemas
   - Habilite JavaScript

3. **Teste com dados de exemplo**
   - Comece com um arquivo CSV pequeno
   - Verifique se os dados aparecem corretamente

## 📄 Licença

Desenvolvido para análise profissional de observações de segurança em manufatura.

## 🎉 Versão

**Sistema IAS Manufatura Dashboard v2.0**  
Última atualização: 13/01/2026  
Status: ✅ Funcionando e Estável

---

**Desenvolvido com ❤️ para segurança em manufatura**
