-- ServerScriptService/PrivateServerManager.lua
-- Retorna o access code presente no link de share que o dono forneceu.

local TeleportService = game:GetService("TeleportService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local remoteName = "RequestPrivateServer"

-- Link fornecido (cole aqui o link que você mandou)
local SHARE_LINK = "https://www.roblox.com/share?code=5f8db3c35e64f44cb89c0aa1b2d87441&type=Server"

-- Função simples para extrair o valor do parâmetro "code" da URL
local function extractCodeFromLink(link)
    if type(link) ~= "string" then return nil end
    -- Procura "code=" e captura caracteres alfanuméricos até & ou fim
    local code = string.match(link, "code=([%w%-_]+)")
    return code
end

-- Garantir que exista o RemoteFunction
local remote = ReplicatedStorage:FindFirstChild(remoteName)
if not remote then
    remote = Instance.new("RemoteFunction")
    remote.Name = remoteName
    remote.Parent = ReplicatedStorage
end

-- Código extraído do link (fixo)
local SHARED_SERVER_CODE = extractCodeFromLink(SHARE_LINK)

if not SHARED_SERVER_CODE then
    warn("[PrivateServerManager] Não foi possível extrair o code do SHARE_LINK. Verifique o link.")
end

-- Quando o cliente invocar, retornamos o código do servidor (seguro: servidor controla o valor)
remote.OnServerInvoke = function(player)
    -- Aqui você pode checar permissões (grupos, dono, etc). Atualmente permitimos para qualquer jogador que pedir.
    if not SHARED_SERVER_CODE then
        return { success = false, error = "Código do servidor inválido no servidor." }
    end

    -- Retornamos o code (não chamamos ReserveServer porque você forneceu um access code existente)
    return { success = true, code = SHARED_SERVER_CODE }
end
