# Configuração de Acesso Remoto — SQL Server / Vercel

**Projeto:** KairosJS — Sistema de Gestão EchoInfo  
**Destino:** Técnico de Infraestrutura  
**Objetivo:** Permitir que a aplicação hospedada na Vercel (nuvem, EUA) acesse o banco de dados SQL Server hospedado na Surfix (Recife/PE)

---

## Contexto

A aplicação web **KairosJS** está sendo publicada na plataforma **Vercel** (vercel.com). O banco de dados é um **Microsoft SQL Server** hospedado localmente na Surfix em Recife.

Para que a aplicação funcione em produção, a Vercel precisa se conectar ao SQL Server via internet na **porta 1433 (TCP)**.

---

## O que precisa ser feito

### 1. Liberar acesso externo ao SQL Server

O SQL Server precisa aceitar conexões vindas da internet. Verificar e configurar:

- **SQL Server Configuration Manager** → SQL Server Network Configuration → Protocols for [instância] → **TCP/IP: Enabled**
- Em TCP/IP Properties → IP Addresses → IPAll → **TCP Port: 1433**
- Reiniciar o serviço do SQL Server após alteração

### 2. Liberar a porta 1433 no Firewall do Windows

```powershell
# Executar como Administrador no servidor
New-NetFirewallRule `
  -DisplayName "SQL Server Acesso Remoto" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 1433 `
  -Action Allow
```

### 3. Liberar a porta 1433 no roteador/firewall da Surfix

No equipamento de borda (roteador ou firewall), configurar **Port Forward / NAT**:

| Campo | Valor |
|---|---|
| Protocolo | TCP |
| Porta externa | 1433 |
| IP interno | IP do servidor SQL Server na rede local |
| Porta interna | 1433 |

> Se a Surfix gerencia o firewall, abrir chamado solicitando a liberação da **porta TCP 1433** para o IP do servidor.

### 4. Confirmar o IP público ou hostname de acesso

Informar ao desenvolvedor:
- **IP público** do servidor (ou hostname se houver DNS configurado)
- Exemplo: `187.87.135.xxx` ou `sql.echoinfo.com.br`

Para descobrir o IP público atual do servidor:
```powershell
Invoke-RestMethod -Uri "https://api.ipify.org"
```

### 5. Criar usuário SQL dedicado para a aplicação (recomendado)

Criar um login SQL Server com permissão apenas nos bancos necessários, sem ser `sa`:

```sql
-- Executar no SQL Server Management Studio (SSMS)

-- Criar login
CREATE LOGIN kairos_app WITH PASSWORD = 'SenhaForte@2025!';

-- No banco principal da aplicação
USE [NomeDoBancoPrincipal];
CREATE USER kairos_app FOR LOGIN kairos_app;
ALTER ROLE db_datareader ADD MEMBER kairos_app;
ALTER ROLE db_datawriter ADD MEMBER kairos_app;
GRANT EXECUTE TO kairos_app;

-- No banco master (se houver banco de configuração separado)
USE [NomeDoBancoMaster];
CREATE USER kairos_app FOR LOGIN kairos_app;
ALTER ROLE db_datareader ADD MEMBER kairos_app;
ALTER ROLE db_datawriter ADD MEMBER kairos_app;
GRANT EXECUTE TO kairos_app;
```

### 6. Habilitar autenticação mista no SQL Server (se necessário)

Se o SQL Server estiver configurado apenas com **Windows Authentication**, alterar para **SQL Server and Windows Authentication Mode**:

- Abrir **SSMS** → clicar com botão direito no servidor → **Properties**
- Aba **Security** → marcar **SQL Server and Windows Authentication mode**
- Reiniciar o serviço SQL Server

---

## Informações necessárias para o desenvolvedor

Após concluir a configuração, informar:

| Dado | Valor |
|---|---|
| Servidor (IP ou hostname) | `___________________` |
| Porta | `1433` |
| Nome do banco principal | `___________________` |
| Nome do banco master/config | `___________________` |
| Usuário SQL | `___________________` |
| Senha SQL | `___________________` |

---

## Segurança adicional (opcional mas recomendado)

### Restringir acesso por IP (whitelist)

A Vercel publica as faixas de IP dos seus servidores. Configurar o firewall para aceitar conexões na porta 1433 **somente** desses IPs:

- Lista oficial: https://vercel.com/docs/security/deployment-protection/firewall-for-ip-blocking

> **Atenção:** Os IPs da Vercel podem variar. Para maior estabilidade, considerar o uso de **Vercel Pro** que oferece IPs de saída fixos (Dedicated Egress IPs).

### Alternativa mais segura: Túnel SSH ou VPN

Se não for possível expor a porta 1433 diretamente, uma alternativa é configurar um túnel seguro entre a Vercel e o servidor local usando:

- **SSH Tunnel** via servidor intermediário (VPS)
- **Cloudflare Tunnel** (gratuito) — cria um túnel seguro sem abrir portas no firewall

Solicitar orientação ao desenvolvedor caso prefira esta abordagem.

---

## Teste de conectividade

Após a configuração, o desenvolvedor irá testar a conexão. Caso queira testar manualmente:

```powershell
# Testar se a porta está acessível externamente
Test-NetConnection -ComputerName [IP_PÚBLICO] -Port 1433
```

Resultado esperado: `TcpTestSucceeded : True`

---

## Contato

**Responsável pelo projeto:** Echo Informática  
**E-mail:** sparanhosf@gmail.com
