local redzlib = loadstring(game:HttpGet("https://raw.githubusercontent.com/Th7zn/GUINARIAS/refs/heads/main/Rezdi"))()

local Window = redzlib:MakeWindow({
    Title = "tubers Hub  Versão: v4.01       Brookhaven RP",
    SubTitle = "by silvadeV999",
    SaveFolder = "karregando"
  })

local MinimizeBtn = Window:AddMinimizeButton({
    Button = { 
        Image = "rbxassetid://85184918166828", 
        BackgroundTransparency = 0, 
        Size = UDim2.new(0, 50, 0, 50),  -- Aumentado de 40 para 60
        ScaleType = Enum.ScaleType.Fit
    },
    Corner = { CornerRadius = UDim.new(35, 1) },
})

local TabMenu = Window:MakeTab({"Menu", "info"})
local TabAvatar = Window:MakeTab({"Avatar", "shirt"})
local TabFun= Window:MakeTab({"Funções", "fun"})
local TabShield = Window:MakeTab({"Proteções", "shieldcheck"})
local TabTroll = Window:MakeTab({"Troll", "skull"}) 
local TabMusicall = Window:MakeTab({"Music all", "radio"})
local TabHouse = Window:MakeTab({"House", "Home"})
local TabCar = Window:MakeTab({"Car", "Car"}) 
local TabScript = Window:MakeTab({"Scripts", "terminal"})

--------------------------------------------------------------------------------------------------------------------------------
                                                   -- === TabMenu: Começo V4.1 NEW ERA === --
---------------------------------------------------------------------------------------------------------------------------------

TabMenu:AddDiscordInvite({
    Name = "tubers Hub",
    Description = "https://discord.gg/eH2zEtdh9",
    Logo = "rbxassetid://85184918166828",
    Invite = "https://discord.gg/eH2zEtdh9",
})

local Section = TabMenu:AddSection({ Name = "credits"})

local Paragraph = TabMenu:AddParagraph({"Criadores", "silvadeV"})

local Paragraph = TabMenu:AddParagraph({"Créditos", "silvadeV"})

local Paragraph = TabMenu:AddParagraph({"Subs", "Sem subs por enquanto"})

TabMenu:AddSection({ "Rejoin" })

TabMenu:AddButton({
    Name = "Rejoin",
    Description = "Primeira função caso não queira nesse servidor",
    Callback = function()
        local TeleportService = game:GetService("TeleportService")
        TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, game.Players.LocalPlayer)
    end
})

--------------------------------------------------------------------------------------------------------------------------------
                                                   -- === TabAvatar: AVATAR === --
---------------------------------------------------------------------------------------------------------------------------------
local Section = TabAvatar:AddSection({"Copy Avatar"})

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Remotes = ReplicatedStorage:WaitForChild("Remotes")

local valor_do_nome_do_joagdor
local Target = nil

local function GetPlayerNames()
    local playerNames = {}
    for _, player in ipairs(Players:GetPlayers()) do
        if player.Name ~= LocalPlayer.Name then
            table.insert(playerNames, player.Name)
        end
    end
    return playerNames
end

local Dropdown = TabAvatar:AddDropdown({
    Name = "Players List",
    Description = "",
    Options = GetPlayerNames(),
    Default = "",
    Flag = "player list",
    Callback = function(playername)
        valor_do_nome_do_joagdor = playername
        Target = playername -- Conectar o dropdown ao Copy Avatar
    end
})

local function UptadePlayers()
    Dropdown:Set(GetPlayerNames())
end

UptadePlayers()

TabAvatar:AddButton({"Atualizar lista", function()
    UptadePlayers()
end})

Players.PlayerAdded:Connect(UptadePlayers)
Players.PlayerRemoving:Connect(UptadePlayers)

TabAvatar:AddButton({
    Name = "Copy Avatar",
    Callback = function()
        if not Target then return end

        local LP = Players.LocalPlayer
        local LChar = LP.Character
        local TPlayer = Players:FindFirstChild(Target)

        if TPlayer and TPlayer.Character then
            local LHumanoid = LChar and LChar:FindFirstChildOfClass("Humanoid")
            local THumanoid = TPlayer.Character:FindFirstChildOfClass("Humanoid")

            if LHumanoid and THumanoid then
                -- RESETAR LOCALPLAYER
                local LDesc = LHumanoid:GetAppliedDescription()

                -- Remover acessórios, roupas e face atuais
                for _, acc in ipairs(LDesc:GetAccessories(true)) do
                    if acc.AssetId and tonumber(acc.AssetId) then
                        Remotes.Wear:InvokeServer(tonumber(acc.AssetId))
                        task.wait(0.2)
                    end
                end

                if tonumber(LDesc.Shirt) then
                    Remotes.Wear:InvokeServer(tonumber(LDesc.Shirt))
                    task.wait(0.2)
                end

                if tonumber(LDesc.Pants) then
                    Remotes.Wear:InvokeServer(tonumber(LDesc.Pants))
                    task.wait(0.2)
                end

                if tonumber(LDesc.Face) then
                    Remotes.Wear:InvokeServer(tonumber(LDesc.Face))
                    task.wait(0.2)
                end

                local PDesc = THumanoid:GetAppliedDescription()

                -- Enviar partes do corpo
                local argsBody = {
                    [1] = {
                        [1] = PDesc.Torso,
                        [2] = PDesc.RightArm,
                        [3] = PDesc.LeftArm,
                        [4] = PDesc.RightLeg,
                        [5] = PDesc.LeftLeg,
                        [6] = PDesc.Head
                    }
                }
                Remotes.ChangeCharacterBody:InvokeServer(unpack(argsBody))
                task.wait(0.5)

                if tonumber(PDesc.Shirt) then
                    Remotes.Wear:InvokeServer(tonumber(PDesc.Shirt))
                    task.wait(0.3)
                end

                if tonumber(PDesc.Pants) then
                    Remotes.Wear:InvokeServer(tonumber(PDesc.Pants))
                    task.wait(0.3)
                end

                if tonumber(PDesc.Face) then
                    Remotes.Wear:InvokeServer(tonumber(PDesc.Face))
                    task.wait(0.3)
                end

                for _, v in ipairs(PDesc:GetAccessories(true)) do
                    if v.AssetId and tonumber(v.AssetId) then
                        Remotes.Wear:InvokeServer(tonumber(v.AssetId))
                        task.wait(0.3)
                    end
                end

                local SkinColor = TPlayer.Character:FindFirstChild("Body Colors")
                if SkinColor then
                    Remotes.ChangeBodyColor:FireServer(tostring(SkinColor.HeadColor))
                    task.wait(0.3)
                end

                if tonumber(PDesc.IdleAnimation) then
                    Remotes.Wear:InvokeServer(tonumber(PDesc.IdleAnimation))
                    task.wait(0.3)
                end

                -- Nome, bio e cor
                local Bag = TPlayer:FindFirstChild("PlayersBag")
                if Bag then
                    if Bag:FindFirstChild("RPName") and Bag.RPName.Value ~= "" then
                        Remotes.RPNameText:FireServer("RolePlayName", Bag.RPName.Value)
                        task.wait(0.3)
                    end
                    if Bag:FindFirstChild("RPBio") and Bag.RPBio.Value ~= "" then
                        Remotes.RPNameText:FireServer("RolePlayBio", Bag.RPBio.Value)
                        task.wait(0.3)
                    end
                    if Bag:FindFirstChild("RPNameColor") then
                        Remotes.RPNameColor:FireServer("PickingRPNameColor", Bag.RPNameColor.Value)
                        task.wait(0.3)
                    end
                    if Bag:FindFirstChild("RPBioColor") then
                        Remotes.RPNameColor:FireServer("PickingRPBioColor", Bag.RPBioColor.Value)
                        task.wait(0.3)
                    end
                end
            end
        end
    end
})


--------------------------------------------------------------------------------------------------------------------------------
                                                   -- === TabFun: FUNÇÃO=== --
---------------------------------------------------------------------------------------------------------------------------------
TabFun:AddSection({ "Fly GUI" })

TabFun:AddButton({
    Name = "Fly",
    Description = "Carrega um GUI de fly universal",
    Callback = function()
        local success, _ = pcall(function()
            loadstring(game:HttpGet("https://rawscripts.net/raw/Universal-Script-Fly-gui-v3-30439"))()
        end)

        game.StarterGui:SetCore("SendNotification", {
            Title = success and "Sucesso" or "Erro",
            Text = success and "Fly GUI carregado!" or "Falha ao carregar o Fly GUI.",
            Duration = 5
        })
    end
})

local Section = TabFun:AddSection({"Funções RGB"})

local isNameActive = false
local isBioActive = false

local SectionRGBName = TabFun:AddSection({
    Name = "Name RGB"
})

TabFun:AddToggle({
    Name = "Name RGB",
    Description = "Make the Name colorful",
    Default = false,
    Callback = function(value)
        isNameActive = value
    end
})

local SectionRGBBio = TabFun:AddSection({
    Name = "Bio"
})

TabFun:AddToggle({
    Name = "Bio RGB",
    Description = "Make the Bio colorful",
    Default = false,
    Callback = function(value)
        isBioActive = value
    end
})


local vibrantColors = {
    Color3.fromRGB(255, 0, 0),
    Color3.fromRGB(0, 255, 0),
    Color3.fromRGB(0, 0, 255),
    Color3.fromRGB(255, 255, 0),
    Color3.fromRGB(255, 0, 255),
    Color3.fromRGB(0, 255, 255),
    Color3.fromRGB(255, 165, 0),
    Color3.fromRGB(128, 0, 128),
    Color3.fromRGB(255, 20, 147)
}

spawn(function()
    while true do
        if isNameActive then
            local randomColor = vibrantColors[math.random(#vibrantColors)]
            local args = {
                [1] = "PickingRPNameColor",
                [2] = randomColor
            }
            game:GetService("ReplicatedStorage").RE:FindFirstChild("1RPNam1eColo1r"):FireServer(unpack(args))
        end
        wait(0.1)
    end
end)

spawn(function()
    while true do
        if isBioActive then
            local randomColor = vibrantColors[math.random(#vibrantColors)]
            local args = {
                [1] = "PickingRPBioColor",
                [2] = randomColor
            }
            game:GetService("ReplicatedStorage").RE:FindFirstChild("1RPNam1eColo1r"):FireServer(unpack(args))
        end
        wait(0.1)
    end
end)

-- Velocidade controlada pelo slider (quanto maior, mais rápido)
local rgbSpeed = 1

TabFun:AddSlider({
    Name = "Velocidade RGB",
    Description = "Aumenta a velocidade do efeito RGB",
    Min = 1,
    Max = 5,
    Increase = 1,
    Default = 3,
    Callback = function(Value)
        rgbSpeed = Value
    end
})

-- Função para criar cor RGB suave com HSV
local function getRainbowColor(speedMultiplier)
    local h = (tick() * speedMultiplier % 5) / 5 -- gira o hue suavemente de 0 a 1
    return Color3.fromHSV(h, 1, 1)
end

-- Função para disparar eventos
local function fireServer(eventName, args)
    local event = game:GetService("ReplicatedStorage"):FindFirstChild("RE")
    if event and event:FindFirstChild(eventName) then
        pcall(function()
            event[eventName]:FireServer(unpack(args))
        end)
    end
end

local Section = TabFun:AddSection({"RGB para usar em você"})

-- Nome + Bio RGB  juntos
local nameBioRGBActive = false
TabFun:AddToggle({
    Name = "Nome + Bio RGB ",
    Default = false,
    Callback = function(state)
        nameBioRGBActive = state
        if state then
            task.spawn(function()
                while nameBioRGBActive and LocalPlayer.Character do
                    local color = getRainbowColor(rgbSpeed)
                    fireServer("1RPNam1eColo1r", { "PickingRPNameColor", color })
                    fireServer("1RPNam1eColo1r", { "PickingRPBioColor", color })
                    task.wait(0.03)
                end
            end)
        end
    end
})

TabFun:AddSection({ "TP Mapa" })

local teleportPlayer = game.Players.LocalPlayer
local teleportLocation = "Morro" -- Valor padrão

local locations = {
    ["Morro"] = Vector3.new(-348.64, 65.94, -458.08),
    ["Praça"] = Vector3.new(-26.17, 3.48, -0.93),
    ["Banco"] = Vector3.new(1.99, 3.32, 236.65),
    ["Hospital"] = Vector3.new(-303.2, 3.40, 13.74),
    ["Prefeitura"] = Vector3.new(-354.65, 7.32, -102.16),
    ["Fazenda"] = Vector3.new(-766.41, 2.92, -61.10),
    ["Mercado"] = Vector3.new(16.31, 3.32, -107.07),
    ["Shopping"] = Vector3.new(151.05, 3.52, -190.64),
    ["Aeroporto"] = Vector3.new(290.23, 4.32, 42.57),
    ["Hotel"] = Vector3.new(159.10, 3.32, 164.97),
    ["Beira-mar 1"] = Vector3.new(55.69, 2.94, -1403.60),
    ["Beira-mar 2"] = Vector3.new(42.39, 2.94, 1336.14)
}

TabFun:AddDropdown({
    Name = "Locais de Brookhaven",
    Description = "Selecione um local para teleportar",
    Default = teleportLocation,
    Multi = false,
    Options = {
        "Morro",
        "Praça",
        "Banco",
        "Hospital",
        "Prefeitura",
        "Fazenda",
        "Mercado",
        "Shopping",
        "Aeroporto",
        "Hotel",
        "Beira-mar 1",
        "Beira-mar 2"
    },
    Callback = function(value)
        teleportLocation = value
    end
})

TabFun:AddButton({
    Name = "Teleportar",
    Description = "Teleporta para o local selecionado",
    Callback = function()
        if teleportPlayer.Character and teleportPlayer.Character:FindFirstChild("HumanoidRootPart") then
            local humanoidRootPart = teleportPlayer.Character.HumanoidRootPart
            local humanoid = teleportPlayer.Character:FindFirstChildOfClass("Humanoid")
            local pos = locations[teleportLocation]
            if pos then
                pcall(function()
                    if humanoid then
                        humanoid:ChangeState(Enum.HumanoidStateType.Physics)
                        humanoid.WalkSpeed = 0
                    end
                    humanoidRootPart.Anchored = true
                    humanoidRootPart.CFrame = CFrame.new(pos)
                    task.wait(0.4)
                    humanoidRootPart.Anchored = false
                    if humanoid then
                        humanoid.WalkSpeed = 16
                        humanoid:ChangeState(Enum.HumanoidStateType.Running)
                    end
                end)
            end
        end
    end
})

TabFun:AddSection({ "Spin R6" })

-- Variáveis para controlar o spin
local spinEnabled = false
local spinSpeed = 50
local spinConnection

-- Função para aplicar o spin
local function applySpin()
    if spinConnection then
        spinConnection:Disconnect()
        spinConnection = nil
    end

    if spinEnabled then
        spinConnection = game:GetService("RunService").Heartbeat:Connect(function()
            local character = game.Players.LocalPlayer.Character
            if character and character:FindFirstChild("Humanoid") and character:FindFirstChild("HumanoidRootPart") then
                local humanoid = character.Humanoid
                local rootPart = character.HumanoidRootPart
                
                -- Spin forte aplicado diretamente na rotação
                rootPart.CFrame = rootPart.CFrame * CFrame.Angles(0, math.rad(spinSpeed), 0)
            end
        end)
    end
end

-- Toggle do Spin
TabFun:AddToggle({
    Name = "Ativar Spin R6",
    Default = false,
    Callback = function(value)
        spinEnabled = value
        applySpin()
        
        game.StarterGui:SetCore("SendNotification", {
            Title = "Spin R6",
            Text = spinEnabled and "Spin ativado!" or "Spin desativado!",
            Duration = 3
        })
    end
})

-- Slider para controlar a velocidade do spin
TabFun:AddSlider({
    Name = "Velocidade do Spin",
    Min = 10,
    Max = 200,
    Default = 50,
    Color = Color3.fromRGB(255, 255, 255),
    Increment = 1,
    Callback = function(value)
        spinSpeed = value
        -- Se o spin estiver ativo, atualiza em tempo real
        if spinEnabled then
            applySpin()
        end
    end
})

TabFun:AddSlider({
    Name = "Speed Player",
    Increase = 1,
    MinValue = 16,
    MaxValue = 888,
    Default = 16,
    Callback = function(Value)
        local player = game.Players.LocalPlayer
        local character = player.Character or player.CharacterAdded:Wait()
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        
        if humanoid then
            humanoid.WalkSpeed = Value
        end
    end
 })
 
 TabFun:AddSlider({
    Name = "Jumppower",
    Increase = 1,
    MinValue = 50,
    MaxValue = 500,
    Default = 50,
    Callback = function(Value)
        local player = game.Players.LocalPlayer
        local character = player.Character or player.CharacterAdded:Wait()
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        
        if humanoid then
            humanoid.JumpPower = Value
        end
    end
 })
 
 TabFun:AddSlider({
    Name = "Gravidade",
    Increase = 1,
    MinValue = 0,
    MaxValue = 10000,
    Default = 196.2,
    Callback = function(Value)
        game.Workspace.Gravity = Value
    end
 })
 
 local InfiniteJumpEnabled = false
 
 game:GetService("UserInputService").JumpRequest:Connect(function()
    if InfiniteJumpEnabled then
       local character = game.Players.LocalPlayer.Character
       if character and character:FindFirstChild("Humanoid") then
          character.Humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
       end
    end
 end)

 TabFun:AddButton({
    Name = "Resetar tudo",
    Description = "Desliga Speed Player/Jumppower/Gravidade",
    Callback = function()
        -- Resetar Speed
        local player = game.Players.LocalPlayer
        local character = player.Character or player.CharacterAdded:Wait()
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.WalkSpeed = 16 -- Valor padrão do Speed
            humanoid.JumpPower = 50 -- Valor padrão do JumpPower
        end
        
        -- Resetar Gravity
        game.Workspace.Gravity = 196.2 -- Valor padrão da gravidade
        
        -- Desativar Infinite Jump
        InfiniteJumpEnabled = false
    end
})

local SectionNames = TabFun:AddSection({
    Name = "Custom Names"
})

local names = {
    {"Plínio", "𒆜Plínio𒆜"},
    {"Medusa", "M◦e◦d◦u◦s◦a"},
    {"Luffy", "Luffy⚓D.Monkey"},
    {"CO0LKID", "𒆜CO0LKID𒆜"},
    {"Meliodas", "Ｍｅｌｉｏｄａｓ"},
}

for _, name in ipairs(names) do
    TabFun:AddButton({
        Name = name[1],
        Callback = function()
            local remote = game:GetService("ReplicatedStorage").RE["1RPNam1eTex1t"]
            if remote then
                remote:FireServer("RolePlayName", name[2])
            else
                warn("RemoteEvent 1RPNam1eTex1t não encontrado!")
            end
        end
    })
end

local SectionBios = TabFun:AddSection({
    Name = "Bios prontas"
})

local bios = {
    {"Adm", "ADM_MATADOR_DE_MANDRAKES"},
    {"Sem Dona", "Śėm Đōņā"},
    {"Kughie_999", "【K】【u】【g】【h】【i】【e】_999"},
    {"Mandrake", "MΔNDRΔKΞ⚡001"},
    {"MotoMoto", "MotoMoto_Pro"},
    {"Gado", "ɢᴀᴅᴏ"},
    {"Fé em Deus", "D͏e͏u͏s͏ ͏A͏c͏i͏m͏a͏ ͏d͏e͏ ͏T͏u͏d͏o͏"},
}

for _, bio in ipairs(bios) do
    TabFun:AddButton({
        Name = bio[1],
        Callback = function()
            local remote = game:GetService("ReplicatedStorage").RE["1RPNam1eTex1t"]
            if remote then
                remote:FireServer("RolePlayBio", bio[2])
                print("Bio alterada para: " .. bio[2])
            else
                warn("RemoteEvent 1RPNam1eTex1t 
