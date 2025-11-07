# Azure Terraform Modules

Este repositório contém módulos Terraform para provisionamento de recursos Azure, organizados em duas categorias principais:

## Estrutura de Pastas

### `/azure/ad/` - Azure Active Directory
Módulos para gerenciamento de identidade e acesso:

- **azuread_directory_role** - Cria roles de diretório do Azure AD
- **azuread_directory_role_assignment** - Atribui roles a principals
- **azuread_directory_role_member** - Adiciona membros a roles de diretório
- **azuread_group** - Cria grupos de segurança do Azure AD
- **azuread_group_member** - Adiciona membros a grupos
- **azuread_user** - Cria usuários no Azure AD

### `/azure/rm/` - Azure Resource Manager
Módulos para recursos de infraestrutura Azure:

#### Compute
- **azurerm_availability_set** - Conjuntos de disponibilidade para VMs
- **azurerm_linux_virtual_machine** - Máquinas virtuais Linux
- **azurerm_windows_virtual_machine** - Máquinas virtuais Windows
- **azurerm_virtual_machine** - Máquinas virtuais (modelo clássico)

#### Network
- **azurerm_virtual_network** - Redes virtuais
- **azurerm_subnet** - Sub-redes
- **azurerm_network_interface** - Interfaces de rede
- **azurerm_network_security_group** - Grupos de segurança de rede
- **azurerm_network_security_rule** - Regras de segurança
- **azurerm_public_ip** - IPs públicos
- **azurerm_bastion_host** - Hosts Bastion para acesso seguro
- **azurerm_virtual_network_peering** - Peering entre VNets

#### Load Balancing
- **azurerm_lb** - Load Balancers
- **azurerm_lb_backend_address_pool** - Pools de backend
- **azurerm_lb_rule** - Regras de balanceamento
- **azurerm_lb_probe** - Health probes
- **azurerm_lb_nat_rule** - Regras NAT
- **azurerm_lb_outbound_rule** - Regras de saída

#### Routing
- **azurerm_route_table** - Tabelas de rota
- **azurerm_route** - Rotas personalizadas
- **azurerm_virtual_wan** - Virtual WAN
- **azurerm_virtual_hub** - Hubs virtuais
- **azurerm_virtual_hub_connection** - Conexões de hub

#### Storage
- **azurerm_storage_account** - Contas de armazenamento
- **azurerm_storage_share** - Compartilhamentos de arquivo

#### Management
- **azurerm_resource_group** - Grupos de recursos
- **azurerm_role_assignment** - Atribuições de função RBAC
- **azurerm_resource_group_template_deployment** - Deployments ARM

#### Associations
- **azurerm_network_interface_backend_address_pool_association**
- **azurerm_network_interface_nat_rule_association**
- **azurerm_network_interface_security_group_association**
- **azurerm_subnet_network_security_group_association**
- **azurerm_subnet_route_table_association**

## Como Usar

### 1. Estrutura Básica
Cada módulo contém:
- `*.tf` - Definição do recurso principal
- `variables.tf` - Variáveis de entrada
- `output` - Saída do recurso criado

### 2. Exemplo de Uso

```hcl
module "resource_group" {
  source = "./azure/rm/azurerm_resource_group"
  
  name     = "my-rg"
  location = "East US"
  tags     = {
    Environment = "dev"
  }
}

module "virtual_network" {
  source = "./azure/rm/azurerm_virtual_network"
  
  resource_group_name = module.resource_group.resource_group.name
  location           = module.resource_group.resource_group.location
  name              = "my-vnet"
  address_space     = ["10.0.0.0/16"]
}
```

### 3. Referenciando Outputs
Use `module.<nome_do_modulo>.<nome_do_output>` para referenciar recursos:

```hcl
# Referencia o ID da VNet
subnet_id = module.virtual_network.virtual_network.id
```

### 4. Variáveis Obrigatórias
Consulte o arquivo `variables.tf` de cada módulo para identificar variáveis obrigatórias (sem `default`).

## Pré-requisitos

- Terraform >= 0.14
- Provider AzureRM configurado
- Provider AzureAD configurado (para módulos AD)
- Autenticação Azure configurada (Azure CLI, Service Principal, ou Managed Identity)