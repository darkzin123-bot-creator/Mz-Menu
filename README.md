-- Dark Angel Script
-- Criador: by Dark Angel
-- Versão: 1.0
-- Sistema de Key Ativado

local DarkAngel = {}
DarkAngel.Version = "1.0"
DarkAngel.Creator = "Dark Angel"

-- Sistema de Keys
local KeySystem = {
    Enabled = true,
    Keys = {
        "DARKANGEL2025",
        "DARKANGELRP",
        "BYDARKANGELKEY",
        "RECOILRP2025"
    },
    CurrentKey = "",
    Validated = false
}

-- Configurações
local Config = {
    Aimbot = {
        Enabled = false,
        FOV = 100,
        Smoothness = 5,
        TargetPart = "Head",
        VisibleCheck = true,
        TeamCheck = true
    },
    ESP = {
        Enabled = false,
        ShowName = true,
        ShowDistance = true,
        ShowHealth = true,
        TeamCheck = true,
        Color = Color3.fromRGB(255, 0, 0)
    },
    WallCheck = {
        Enabled = true
    }
}

-- Serviços
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer

-- Variáveis globais
local ESPObjects = {}
local AimbotTarget = nil
local MainGUI = nil

-- Função de Notificação
local function Notify(title, text, duration)
    local NotifGui = Instance.new("ScreenGui")
    NotifGui.Name = "DarkAngelNotif"
    NotifGui.Parent = game.CoreGui
    
    local NotifFrame = Instance.new("Frame")
    NotifFrame.Size = UDim2.new(0, 300, 0, 80)
    NotifFrame.Position = UDim2.new(1, -320, 0, 20)
    NotifFrame.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
    NotifFrame.BorderSizePixel = 0
    NotifFrame.Parent = NotifGui
    
    local Corner = Instance.new("UICorner")
    Corner.CornerRadius = UDim.new(0, 8)
    Corner.Parent = NotifFrame
    
    local TitleLabel = Instance.new("TextLabel")
    TitleLabel.Size = UDim2.new(1, -20, 0, 25)
    TitleLabel.Position = UDim2.new(0, 10, 0, 5)
    TitleLabel.BackgroundTransparency = 1
    TitleLabel.Font = Enum.Font.SourceSansBold
    TitleLabel.Text = title
    TitleLabel.TextColor3 = Color3.fromRGB(255, 0, 0)
    TitleLabel.TextSize = 16
    TitleLabel.TextXAlignment = Enum.TextXAlignment.Left
    TitleLabel.Parent = NotifFrame
    
    local TextLabel = Instance.new("TextLabel")
    TextLabel.Size = UDim2.new(1, -20, 0, 45)
    TextLabel.Position = UDim2.new(0, 10, 0, 30)
    TextLabel.BackgroundTransparency = 1
    TextLabel.Font = Enum.Font.SourceSans
    TextLabel.Text = text
    TextLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
    TextLabel.TextSize = 14
    TextLabel.TextXAlignment = Enum.TextXAlignment.Left
    TextLabel.TextWrapped = true
    TextLabel.Parent = NotifFrame
    
    wait(duration or 3)
    NotifGui:Destroy()
end

-- Interface de Key
function KeySystem:CreateGUI()
    local ScreenGui = Instance.new("ScreenGui")
    ScreenGui.Name = "DarkAngelKeySystem"
    ScreenGui.ResetOnSpawn = false
    ScreenGui.Parent = game.CoreGui
    
    local MainFrame = Instance.new("Frame")
    MainFrame.Name = "MainFrame"
    MainFrame.Size = UDim2.new(0, 400, 0, 250)
    MainFrame.Position = UDim2.new(0.5, -200, 0.5, -125)
    MainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
    MainFrame.BorderSizePixel = 0
    MainFrame.Active = true
    MainFrame.Draggable = true
    MainFrame.Parent = ScreenGui
    
    local UICorner = Instance.new("UICorner")
    UICorner.CornerRadius = UDim.new(0, 10)
    UICorner.Parent = MainFrame
    
    local Title = Instance.new("TextLabel")
    Title.Name = "Title"
    Title.Size = UDim2.new(1, 0, 0, 50)
    Title.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
    Title.BorderSizePixel = 0
    Title.Font = Enum.Font.SourceSansBold
    Title.Text = "🔥 DARK ANGEL KEY SYSTEM 🔥"
    Title.TextColor3 = Color3.fromRGB(255, 255, 255)
    Title.TextSize = 20
    Title.Parent = MainFrame
    
    local TitleCorner = Instance.new("UICorner")
    TitleCorner.CornerRadius = UDim.new(0, 10)
    TitleCorner.Parent = Title
    
    local CreatorLabel = Instance.new("TextLabel")
    CreatorLabel.Name = "Creator"
    CreatorLabel.Size = UDim2.new(1, -20, 0, 30)
    CreatorLabel.Position = UDim2.new(0, 10, 0, 60)
    CreatorLabel.BackgroundTransparency = 1
    CreatorLabel.Font = Enum.Font.SourceSans
    CreatorLabel.Text = "Criador: by Dark Angel"
    CreatorLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
    CreatorLabel.TextSize = 14
    CreatorLabel.Parent = MainFrame
    
    local InfoLabel = Instance.new("TextLabel")
    InfoLabel.Name = "Info"
    InfoLabel.Size = UDim2.new(1, -20, 0, 30)
    InfoLabel.Position = UDim2.new(0, 10, 0, 90)
    InfoLabel.BackgroundTransparency = 1
    InfoLabel.Font = Enum.Font.SourceSans
    InfoLabel.Text = "Digite a key para ativar o script"
    InfoLabel.TextColor3 = Color3.fromRGB(150, 150, 150)
    InfoLabel.TextSize = 12
    InfoLabel.Parent = MainFrame
    
    local KeyInput = Instance.new("TextBox")
    KeyInput.Name = "KeyInput"
    KeyInput.Size = UDim2.new(1, -40, 0, 40)
    KeyInput.Position = UDim2.new(0, 20, 0, 130)
    KeyInput.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    KeyInput.BorderSizePixel = 0
    KeyInput.Font = Enum.Font.SourceSans
    KeyInput.PlaceholderText = "Digite a key aqui..."
    KeyInput.Text = ""
    KeyInput.TextColor3 = Color3.fromRGB(255, 255, 255)
    KeyInput.TextSize = 14
    KeyInput.ClearTextOnFocus = false
    KeyInput.Parent = MainFrame
    
    local KeyCorner = Instance.new("UICorner")
    KeyCorner.CornerRadius = UDim.new(0, 5)
    KeyCorner.Parent = KeyInput
    
    local ValidateButton = Instance.new("TextButton")
    ValidateButton.Name = "ValidateButton"
    ValidateButton.Size = UDim2.new(0, 150, 0, 40)
    ValidateButton.Position = UDim2.new(0.5, -75, 0, 190)
    ValidateButton.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
    ValidateButton.BorderSizePixel = 0
    ValidateButton.Font = Enum.Font.SourceSansBold
    ValidateButton.Text = "VALIDAR KEY"
    ValidateButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    ValidateButton.TextSize = 16
    ValidateButton.Parent = MainFrame
    
    local ButtonCorner = Instance.new("UICorner")
    ButtonCorner.CornerRadius = UDim.new(0, 5)
    ButtonCorner.Parent = ValidateButton
    
    ValidateButton.MouseButton1Click:Connect(function()
        local inputKey = KeyInput.Text
        if self:ValidateKey(inputKey) then
            InfoLabel.Text = "✅ KEY VÁLIDA! Carregando..."
            InfoLabel.TextColor3 = Color3.fromRGB(0, 255, 0)
            wait(1)
            ScreenGui:Destroy()
            spawn(function()
                DarkAngel:Initialize()
            end)
        else
            InfoLabel.Text = "❌ KEY INVÁLIDA! Tente novamente."
            InfoLabel.TextColor3 = Color3.fromRGB(255, 0, 0)
            KeyInput.Text = ""
        end
    end)
    
    return ScreenGui
end

function KeySystem:ValidateKey(key)
    for _, validKey in pairs(self.Keys) do
        if key == validKey then
            self.Validated = true
            self.CurrentKey = key
            return true
        end
    end
    return false
end

-- Criar Menu Principal
function DarkAngel:CreateMainGUI()
    local ScreenGui = Instance.new("ScreenGui")
    ScreenGui.Name = "DarkAngelMain"
    ScreenGui.ResetOnSpawn = false
    ScreenGui.Parent = game.CoreGui
    MainGUI = ScreenGui
    
    local MainFrame = Instance.new("Frame")
    MainFrame.Name = "MainFrame"
    MainFrame.Size = UDim2.new(0, 250, 0, 300)
    MainFrame.Position = UDim2.new(0, 20, 0.5, -150)
    MainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
    MainFrame.BorderSizePixel = 0
    MainFrame.Active = true
    MainFrame.Draggable = true
    MainFrame.Parent = ScreenGui
    
    local Corner = Instance.new("UICorner")
    Corner.CornerRadius = UDim.new(0, 10)
    Corner.Parent = MainFrame
    
    local Title = Instance.new("TextLabel")
    Title.Size = UDim2.new(1, 0, 0, 40)
    Title.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
    Title.BorderSizePixel = 0
    Title.Font = Enum.Font.SourceSansBold
    Title.Text = "DARK ANGEL"
    Title.TextColor3 = Color3.fromRGB(255, 255, 255)
    Title.TextSize = 18
    Title.Parent = MainFrame
    
    local TitleCorner = Instance.new("UICorner")
    TitleCorner.CornerRadius = UDim.new(0, 10)
    TitleCorner.Parent = Title
    
    local Creator = Instance.new("TextLabel")
    Creator.Size = UDim2.new(1, 0, 0, 25)
    Creator.Position = UDim2.new(0, 0, 0, 40)
    Creator.BackgroundTransparency = 1
    Creator.Font = Enum.Font.SourceSans
    Creator.Text = "by Dark Angel"
    Creator.TextColor3 = Color3.fromRGB(150, 150, 150)
    Creator.TextSize = 12
    Creator.Parent = MainFrame
    
    -- Botão Aimbot
    local AimbotBtn = Instance.new("TextButton")
    AimbotBtn.Size = UDim2.new(1, -20, 0, 35)
    AimbotBtn.Position = UDim2.new(0, 10, 0, 75)
    AimbotBtn.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
    AimbotBtn.Font = Enum.Font.SourceSansBold
    AimbotBtn.Text = "Aimbot: OFF"
    AimbotBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    AimbotBtn.TextSize = 14
    AimbotBtn.Parent = MainFrame
    
    local AimbotCorner = Instance.new("UICorner")
    AimbotCorner.CornerRadius = UDim.new(0, 5)
    AimbotCorner.Parent = AimbotBtn
    
    AimbotBtn.MouseButton1Click:Connect(function()
        Config.Aimbot.Enabled = not Config.Aimbot.Enabled
        AimbotBtn.Text = "Aimbot: " .. (Config.Aimbot.Enabled and "ON" or "OFF")
        AimbotBtn.BackgroundColor3 = Config.Aimbot.Enabled and Color3.fromRGB(0, 200, 0) or Color3.fromRGB(45, 45, 45)
        Notify("Dark Angel", "Aimbot " .. (Config.Aimbot.Enabled and "ativado" or "desativado"), 2)
    end)
    
    -- Botão ESP
    local ESPBtn = Instance.new("TextButton")
    ESPBtn.Size = UDim2.new(1, -20, 0, 35)
    ESPBtn.Position = UDim2.new(0, 10, 0, 120)
    ESPBtn.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
    ESPBtn.Font = Enum.Font.SourceSansBold
    ESPBtn.Text = "ESP: OFF"
    ESPBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    ESPBtn.TextSize = 14
    ESPBtn.Parent = MainFrame
    
    local ESPCorner = Instance.new("UICorner")
    ESPCorner.CornerRadius = UDim.new(0, 5)
    ESPCorner.Parent = ESPBtn
    
    ESPBtn.MouseButton1Click:Connect(function()
        Config.ESP.Enabled = not Config.ESP.Enabled
        ESPBtn.Text = "ESP: " .. (Config.ESP.Enabled and "ON" or "OFF")
        ESPBtn.BackgroundColor3 = Config.ESP.Enabled and Color3.fromRGB(0, 200, 0) or Color3.fromRGB(45, 45, 45)
        Notify("Dark Angel", "ESP " .. (Config.ESP.Enabled and "ativado" or "desativado"), 2)
    end)
    
    -- Botão WallCheck
    local WallBtn = Instance.new("TextButton")
    WallBtn.Size = UDim2.new(1, -20, 0, 35)
    WallBtn.Position = UDim2.new(0, 10, 0, 165)
    WallBtn.BackgroundColor3 = Color3.fromRGB(0, 200, 0)
    WallBtn.Font = Enum.Font.SourceSansBold
    WallBtn.Text = "WallCheck: ON"
    WallBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    WallBtn.TextSize = 14
    WallBtn.Parent = MainFrame
    
    local WallCorner = Instance.new("UICorner")
    WallCorner.CornerRadius = UDim.new(0, 5)
    WallCorner.Parent = WallBtn
    
    WallBtn.MouseButton1Click:Connect(function()
        Config.WallCheck.Enabled = not Config.WallCheck.Enabled
        WallBtn.Text = "WallCheck: " .. (Config.WallCheck.Enabled and "ON" or "OFF")
        WallBtn.BackgroundColor3 = Config.WallCheck.Enabled and Color3.fromRGB(0, 200, 0) or Color3.fromRGB(45, 45, 45)
        Notify("Dark Angel", "WallCheck " .. (Config.WallCheck.Enabled and "ativado" or "desativado"), 2)
    end)
    
    -- Info
    local InfoText = Instance.new("TextLabel")
    InfoText.Size = UDim2.new(1, -20, 0, 80)
    InfoText.Position = UDim2.new(0, 10, 0, 210)
    InfoText.BackgroundTransparency = 1
    InfoText.Font = Enum.Font.SourceSans
    InfoText.Text = "Teclas:\nF1 - Toggle Aimbot\nF2 - Toggle ESP\nF3 - Toggle Wall\nINSERT - Menu"
    InfoText.TextColor3 = Color3.fromRGB(150, 150, 150)
    InfoText.TextSize = 11
    InfoText.TextYAlignment = Enum.TextYAlignment.Top
    InfoText.TextXAlignment = Enum.TextXAlignment.Left
    InfoText.Parent = MainFrame
    
    return ScreenGui
end

-- Funções Auxiliares
local function GetDistance(point1, point2)
    return (point1 - point2).Magnitude
end

local function IsVisible(targetPart)
    if not Config.WallCheck.Enabled then return true end
    
    local ray = Ray.new(Camera.CFrame.Position, (targetPart.Position - Camera.CFrame.Position).Unit * 500)
    local part = workspace:FindPartOnRayWithIgnoreList(ray, {LocalPlayer.Character, Camera})
    
    if part then
        return part:IsDescendantOf(targetPart.Parent)
    end
    return false
end

local function IsTeamMate(player)
    if not Config.Aimbot.TeamCheck then return false end
    return player.Team == LocalPlayer.Team
end

-- Sistema de Aimbot
function DarkAngel:GetClosestPlayer()
    local closestPlayer = nil
    local shortestDistance = math.huge
    
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild(Config.Aimbot.TargetPart) then
            if not IsTeamMate(player) then
                local targetPart = player.Character[Config.Aimbot.TargetPart]
                local screenPoint, onScreen = Camera:WorldToViewportPoint(targetPart.Position)
                
                if onScreen then
                    local mousePos = UserInputService:GetMouseLocation()
                    local distance = GetDistance(Vector2.new(screenPoint.X, screenPoint.Y), mousePos)
                    
                    if distance < Config.Aimbot.FOV and distance < shortestDistance then
                        if Config.Aimbot.VisibleCheck then
                            if IsVisible(targetPart) then
                                closestPlayer = player
                                shortestDistance = distance
                            end
                        else
                            closestPlayer = player
                            shortestDistance = distance
                        end
                    end
                end
            end
        end
    end
    
    return closestPlayer
end

function DarkAngel:Aimbot()
    if Config.Aimbot.Enabled then
        AimbotTarget = self:GetClosestPlayer()
        
        if AimbotTarget and AimbotTarget.Character and AimbotTarget.Character:FindFirstChild(Config.Aimbot.TargetPart) then
            local targetPart = AimbotTarget.Character[Config.Aimbot.TargetPart]
            Camera.CFrame = CFrame.new(Camera.CFrame.Position, targetPart.Position)
        end
    end
end

-- Sistema de ESP
function DarkAngel:CreateESP(player)
    if ESPObjects[player] then
        self:RemoveESP(player)
    end
    
    local espFolder = Instance.new("Folder")
    espFolder.Name = "DarkAngel_ESP"
    espFolder.Parent = game.CoreGui
    
    ESPObjects[player] = {folder = espFolder, connection = nil}
    
    local function UpdateESP()
        pcall(function()
            if not player.Character or not player.Character:FindFirstChild("HumanoidRootPart") then return end
            
            for _, child in pairs(espFolder:GetChildren()) do
                child:Destroy()
            end
            
            local hrp = player.Character.HumanoidRootPart
            local screenPos, onScreen = Camera:WorldToViewportPoint(hrp.Position)
            
            if onScreen and Config.ESP.Enabled then
                local distance = GetDistance(Camera.CFrame.Position, hrp.Position)
                
                if Config.ESP.ShowName then
                    local nameLabel = Instance.new("TextLabel")
                    nameLabel.Text = player.Name
                    nameLabel.TextColor3 = Config.ESP.Color
                    nameLabel.BackgroundTransparency = 1
                    nameLabel.Size = UDim2.new(0, 100, 0, 20)
                    nameLabel.Position = UDim2.new(0, screenPos.X - 50, 0, screenPos.Y - 50)
                    nameLabel.Font = Enum.Font.SourceSansBold
                    nameLabel.TextSize = 14
                    nameLabel.Parent = espFolder
                end
                
                if Config.ESP.ShowDistance then
                    local distLabel = Instance.new("TextLabel")
                    distLabel.Text = string.format("%.1f studs", distance)
                    distLabel.TextColor3 = Config.ESP.Color
                    distLabel.BackgroundTransparency = 1
                    distLabel.Size = UDim2.new(0, 100, 0, 20)
                    distLabel.Position = UDim2.new(0, screenPos.X - 50, 0, screenPos.Y - 30)
                    distLabel.Font = Enum.Font.SourceSans
                    distLabel.TextSize = 12
                    distLabel.Parent = espFolder
                end
                
                if Config.ESP.ShowHealth and player.Character:FindFirstChild("Humanoid") then
                    local humanoid = player.Character.Humanoid
                    local healthLabel = Instance.new("TextLabel")
                    healthLabel.Text = string.format("HP: %.0f", humanoid.Health)
                    healthLabel.TextColor3 = Config.ESP.Color
                    healthLabel.BackgroundTransparency = 1
                    healthLabel.Size = UDim2.new(0, 100, 0, 20)
                    healthLabel.Position = UDim2.new(0, screenPos.X - 50, 0, screenPos.Y + 30)
                    healthLabel.Font = Enum.Font.SourceSans
                    healthLabel.TextSize = 12
                    healthLabel.Parent = espFolder
                end
            end
        end)
    end
    
    ESPObjects[player].connection = RunService.RenderStepped:Connect(UpdateESP)
end

function DarkAngel:RemoveESP(player)
    if ESPObjects[player] then
        if ESPObjects[player].connection then
            ESPObjects[player].connection:Disconnect()
        end
        ESPObjects[player].folder:Destroy()
        ESPObjects[player] = nil
    end
end

-- Inicialização
function DarkAngel:Initialize()
    Notify("Dark Angel", "Script carregado com sucesso!", 3)
    
    -- Criar Menu Principal
    self:CreateMainGUI()
    
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            self:CreateESP(player)
        end
    end
    
    Players.PlayerAdded:Connect(function(player)
        self:CreateESP(player)
    end)
    
    Players.PlayerRemoving:Connect(function(player)
        self:RemoveESP(player)
    end)
    
    RunService.RenderStepped:Connect(function()
        self:Aimbot()
    end)
    
    UserInputService.InputBegan:Connect(function(input, processed)
        if not processed then
            if input.KeyCode == Enum.KeyCode.F1 then
                Config.Aimbot.Enabled = not Config.Aimbot.Enabled
                Notify("Dark Angel", "Aimbot: " .. (Config.Aimbot.Enabled and "ON" or "OFF"), 2)
            elseif input.KeyCode == Enum.KeyCode.F2 then
                Config.ESP.Enabled = not Config.ESP.Enabled
                Notify("Dark Angel", "ESP: " .. (Config.ESP.Enabled and "ON" or "OFF"), 2)
            elseif input.KeyCode == Enum.KeyCode.F3 then
                Config.WallCheck.Enabled = not Config.WallCheck.Enabled
                Notify("Dark Angel", "WallCheck: " .. (Config.WallCheck.Enabled and "ON" or "OFF"), 2)
            elseif input.KeyCode == Enum.KeyCode.Insert then
                if MainGUI then
                    MainGUI.Enabled = not MainGUI.Enabled
                end
            end
        end
    end)
end

-- Executar Sistema de Key
if KeySystem.Enabled then
    KeySystem:CreateGUI()
else
    DarkAngel:Initialize()
end

return DarkAngel
