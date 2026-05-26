-- Criar ScreenGui
local player = game.Players.LocalPlayer
local mouse = player:GetMouse()
local camera = game.Workspace.CurrentCamera

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "FFH4X_Panel"
screenGui.Parent = player:WaitForChild("PlayerGui")
screenGui.ResetOnSpawn = false

-- ========== VARIÁVEIS ==========
local aimbotActive = false
local espActive = false
local showFOVCircle = true
local ignoreBots = false
local ignoreDowned = false
local showLines = true
local showBoxes = true
local showHealth = true
local showNames = true
local showEnemyCount = true
local enemyCountSize = 20

local circleRadius = 258
local aimSpeed = 1.0
local fovCircle = nil
local espObjects = {}
local currentTarget = nil
local aiming = false

-- Cores do tema FFH4X
local primaryColor = Color3.fromRGB(0, 255, 255) -- Ciano
local secondaryColor = Color3.fromRGB(255, 0, 255) -- Magenta
local bgColor = Color3.fromRGB(20, 20, 30)
local textColor = Color3.fromRGB(255, 255, 255)

-- ========== CRIAR PAINEL PRINCIPAL ==========
local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 320, 0, 500)
mainFrame.Position = UDim2.new(0.02, 0, 0.1, 0)
mainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 25)
mainFrame.BackgroundTransparency = 0.05
mainFrame.BorderSizePixel = 0
mainFrame.ClipsDescendants = true
mainFrame.Parent = screenGui

local mainCorner = Instance.new("UICorner")
mainCorner.CornerRadius = UDim.new(0, 10)
mainCorner.Parent = mainFrame

-- Borda neon
local border = Instance.new("Frame")
border.Size = UDim2.new(1, 0, 1, 0)
border.BackgroundTransparency = 1
border.BorderSizePixel = 1
border.BorderColor3 = primaryColor
border.Parent = mainFrame

local borderCorner = Instance.new("UICorner")
borderCorner.CornerRadius = UDim.new(0, 10)
borderCorner.Parent = border

-- Título "Pov: vc usa painel ffh4x"
local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, 0, 0, 40)
titleLabel.Position = UDim2.new(0, 0, 0, 0)
titleLabel.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
titleLabel.BackgroundTransparency = 0.3
titleLabel.Text = "Pov: vc usa  painel ffh4x"
titleLabel.TextColor3 = primaryColor
titleLabel.TextScaled = true
titleLabel.Font = Enum.Font.GothamBold
titleLabel.Parent = mainFrame

-- ========== FUNÇÃO PARA CRIAR TOGGLES ESTILO FFH4X ==========
local function createToggle(parent, text, yPos, defaultState, callback)
    local toggleFrame = Instance.new("Frame")
    toggleFrame.Size = UDim2.new(0.9, 0, 0, 35)
    toggleFrame.Position = UDim2.new(0.05, 0, 0, yPos)
    toggleFrame.BackgroundTransparency = 1
    toggleFrame.Parent = parent
    
    local toggleText = Instance.new("TextLabel")
    toggleText.Size = UDim2.new(0.7, 0, 1, 0)
    toggleText.Position = UDim2.new(0, 0, 0, 0)
    toggleText.BackgroundTransparency = 1
    toggleText.Text = text
    toggleText.TextColor3 = textColor
    toggleText.TextScaled = true
    toggleText.Font = Enum.Font.Gotham
    toggleText.TextXAlignment = Enum.TextXAlignment.Left
    toggleText.Parent = toggleFrame
    
    local toggleButton = Instance.new("TextButton")
    toggleButton.Size = UDim2.new(0, 50, 0, 25)
    toggleButton.Position = UDim2.new(0.85, 0, 0.5, -12.5)
    toggleButton.BackgroundColor3 = defaultState and primaryColor or Color3.fromRGB(50, 50, 70)
    toggleButton.Text = defaultState and "ON" or "OFF"
    toggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    toggleButton.TextScaled = true
    toggleButton.Font = Enum.Font.GothamBold
    toggleButton.BorderSizePixel = 0
    toggleButton.Parent = toggleFrame
    
    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0, 4)
    btnCorner.Parent = toggleButton
    
    local state = defaultState
    
    toggleButton.MouseButton1Click:Connect(function()
        state = not state
        toggleButton.BackgroundColor3 = state and primaryColor or Color3.fromRGB(50, 50, 70)
        toggleButton.Text = state and "ON" or "OFF"
        if callback then callback(state) end
    end)
    
    return toggleButton, function() return state end
end

-- ========== FUNÇÃO PARA CRIAR SLIDER ==========
local function createSlider(parent, text, yPos, minVal, maxVal, defaultValue, callback)
    local sliderFrame = Instance.new("Frame")
    sliderFrame.Size = UDim2.new(0.9, 0, 0, 50)
    sliderFrame.Position = UDim2.new(0.05, 0, 0, yPos)
    sliderFrame.BackgroundTransparency = 1
    sliderFrame.Parent = parent
    
    local sliderText = Instance.new("TextLabel")
    sliderText.Size = UDim2.new(0.5, 0, 0.4, 0)
    sliderText.Position = UDim2.new(0, 0, 0, 0)
    sliderText.BackgroundTransparency = 1
    sliderText.Text = text
    sliderText.TextColor3 = textColor
    sliderText.TextScaled = true
    sliderText.Font = Enum.Font.Gotham
    sliderText.TextXAlignment = Enum.TextXAlignment.Left
    sliderText.Parent = sliderFrame
    
    local valueLabel = Instance.new("TextLabel")
    valueLabel.Size = UDim2.new(0.3, 0, 0.4, 0)
    valueLabel.Position = UDim2.new(0.7, 0, 0, 0)
    valueLabel.BackgroundTransparency = 1
    valueLabel.Text = tostring(defaultValue)
    valueLabel.TextColor3 = primaryColor
    valueLabel.TextScaled = true
    valueLabel.Font = Enum.Font.GothamBold
    valueLabel.TextXAlignment = Enum.TextXAlignment.Right
    valueLabel.Parent = sliderFrame
    
    local sliderBar = Instance.new("Frame")
    sliderBar.Size = UDim2.new(1, 0, 0, 4)
    sliderBar.Position = UDim2.new(0, 0, 0.7, 0)
    sliderBar.BackgroundColor3 = Color3.fromRGB(50, 50, 70)
    sliderBar.BorderSizePixel = 0
    sliderBar.Parent = sliderFrame
    
    local sliderFill = Instance.new("Frame")
    sliderFill.Size = UDim2.new((defaultValue - minVal) / (maxVal - minVal), 0, 1, 0)
    sliderFill.BackgroundColor3 = primaryColor
    sliderFill.BorderSizePixel = 0
    sliderFill.Parent = sliderBar
    
    local sliderButton = Instance.new("TextButton")
    sliderButton.Size = UDim2.new(0, 15, 0, 15)
    sliderButton.Position = UDim2.new((defaultValue - minVal) / (maxVal - minVal), -7.5, 0.5, -7.5)
    sliderButton.BackgroundColor3 = primaryColor
    sliderButton.Text = ""
    sliderButton.BorderSizePixel = 0
    sliderButton.Parent = sliderBar
    
    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(1, 0)
    btnCorner.Parent = sliderButton
    
    local dragging = false
    local value = defaultValue
    
    local function updateValue(input)
        local pos = math.clamp((input.Position.X - sliderBar.AbsolutePosition.X) / sliderBar.AbsoluteSize.X, 0, 1)
        value = minVal + (maxVal - minVal) * pos
        value = math.floor(value * 100) / 100
        if text == "FOV" then value = math.floor(value) end
        valueLabel.Text = tostring(value)
        sliderFill.Size = UDim2.new(pos, 0, 1, 0)
        sliderButton.Position = UDim2.new(pos, -7.5, 0.5, -7.5)
        if callback then callback(value) end
    end
    
    sliderButton.MouseButton1Down:Connect(function()
        dragging = true
        local connection
        connection = game:GetService("UserInputService").InputChanged:Connect(function(input)
            if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
                updateValue(input)
            end
        end)
        game:GetService("UserInputService").InputEnded:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 then
                dragging = false
                connection:Disconnect()
            end
        end)
    end)
    
    return function() return value end
end

-- ========== SEÇÃO AIMBOT ==========
local aimbotSection = Instance.new("Frame")
aimbotSection.Size = UDim2.new(1, 0, 0, 150)
aimbotSection.Position = UDim2.new(0, 0, 0, 40)
aimbotSection.BackgroundTransparency = 1
aimbotSection.Parent = mainFrame

local aimbotTitle = Instance.new("TextLabel")
aimbotTitle.Size = UDim2.new(1, 0, 0, 25)
aimbotTitle.Position = UDim2.new(0, 0, 0, 0)
aimbotTitle.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
aimbotTitle.BackgroundTransparency = 0.5
aimbotTitle.Text = "Aimbot"
aimbotTitle.TextColor3 = secondaryColor
aimbotTitle.TextScaled = true
aimbotTitle.Font = Enum.Font.GothamBold
aimbotTitle.Parent = aimbotSection

-- Toggles do aimbot
local aimbotToggle, getAimbotState = createToggle(aimbotSection, "Aimbot", 30, false, function(state)
    aimbotActive = state
    if state then
        createFOVCircle()
        startAimbot()
    else
        if fovCircle then fovCircle:Destroy() end
        stopAimbot()
    end
end)

local fovToggle, getFOVState = createToggle(aimbotSection, "Mostrar Círculo de FOV", 70, true, function(state)
    showFOVCircle = state
    if aimbotActive and state then
        createFOVCircle()
    elseif not state and fovCircle then
        fovCircle:Destroy()
    end
end)

local ignoreBotsToggle = createToggle(aimbotSection, "Ignorar Bots", 110, false, function(state)
    ignoreBots = state
end)

-- ========== SEÇÃO ESP ==========
local espSection = Instance.new("Frame")
espSection.Size = UDim2.new(1, 0, 0, 230)
espSection.Position = UDim2.new(0, 0, 0, 195)
espSection.BackgroundTransparency = 1
espSection.Parent = mainFrame

local espTitle = Instance.new("TextLabel")
espTitle.Size = UDim2.new(1, 0, 0, 25)
espTitle.Position = UDim2.new(0, 0, 0, 0)
espTitle.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
espTitle.BackgroundTransparency = 0.5
espTitle.Text = "ESP"
espTitle.TextColor3 = secondaryColor
espTitle.TextScaled = true
espTitle.Font = Enum.Font.GothamBold
espTitle.Parent = espSection

local espToggle = createToggle(espSection, "Ativar ESP", 30, false, function(state)
    espActive = state
    if state then
        updateESP()
    else
        removeESP()
    end
end)

local linesToggle = createToggle(espSection, "Linhas", 70, true, function(state)
    showLines = state
    if espActive then updateESP() end
end)

local boxesToggle = createToggle(espSection, "Caixas", 110, true, function(state)
    showBoxes = state
    if espActive then updateESP() end
end)

local healthToggle = createToggle(espSection, "Vida", 150, true, function(state)
    showHealth = state
    if espActive then updateESP() end
end)

local namesToggle = createToggle(espSection, "Nomes", 190, true, function(state)
    showNames = state
    if espActive then updateESP() end
end)

-- ========== SEÇÃO CONFIG ==========
local configSection = Instance.new("Frame")
configSection.Size = UDim2.new(1, 0, 0, 120)
configSection.Position = UDim2.new(0, 0, 0, 430)
configSection.BackgroundTransparency = 1
configSection.Parent = mainFrame

local configTitle = Instance.new("TextLabel")
configTitle.Size = UDim2.new(1, 0, 0, 25)
configTitle.Position = UDim2.new(0, 0, 0, 0)
configTitle.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
configTitle.BackgroundTransparency = 0.5
configTitle.Text = "Configurações"
configTitle.TextColor3 = secondaryColor
configTitle.TextScaled = true
configTitle.Font = Enum.Font.GothamBold
configTitle.Parent = configSection

local fovSlider = createSlider(configSection, "FOV", 30, 50, 400, 258, function(value)
    circleRadius = value
    if aimbotActive and showFOVCircle then
        createFOVCircle()
    end
end)

local speedSlider = createSlider(configSection, "Velocidade", 80, 0.1, 2.0, 1.0, function(value)
    aimSpeed = value
end)

-- ========== CÍRCULO DE FOV ==========
function createFOVCircle()
    if fovCircle then fovCircle:Destroy() end
    if not showFOVCircle then return end
    
    local circleContainer = Instance.new("Frame")
    circleContainer.Name = "FOVCircle"
    circleContainer.Size = UDim2.new(0, circleRadius * 2, 0, circleRadius * 2)
    circleContainer.Position = UDim2.new(0.5, -circleRadius, 0.5, -circleRadius)
    circleContainer.BackgroundTransparency = 1
    circleContainer.Parent = screenGui
    
    local circleFrame = Instance.new("Frame")
    circleFrame.Size = UDim2.new(1, 0, 1, 0)
    circleFrame.BackgroundTransparency = 0.85
    circleFrame.BackgroundColor3 = primaryColor
    circleFrame.BorderSizePixel = 2
    circleFrame.BorderColor3 = primaryColor
    circleFrame.Parent = circleContainer
    
    local circleCorner = Instance.new("UICorner")
    circleCorner.CornerRadius = UDim.new(1, 0)
    circleCorner.Parent = circleFrame
    
    -- Mira central
    local dot = Instance.new("Frame")
    dot.Size = UDim2.new(0, 4, 0, 4)
    dot.Position = UDim2.new(0.5, -2, 0.5, -2)
    dot.BackgroundColor3 = primaryColor
    dot.BorderSizePixel = 0
    dot.Parent = circleContainer
    
    local dotCorner = Instance.new("UICorner")
    dotCorner.CornerRadius = UDim.new(1, 0)
    dotCorner.Parent = dot
    
    fovCircle = circleContainer
end

-- ========== ESP FUNCTIONS ==========
function createESP(targetPlayer)
    if not targetPlayer.Character or not targetPlayer.Character:FindFirstChild("Head") then return end
    
    local espGroup = Instance.new("Folder")
    espGroup.Name = "ESP_" .. targetPlayer.Name
    
    if showLines then
        local line = Instance.new("Frame")
        line.Name = "Line"
        line.Size = UDim2.new(0, 2, 0, 0)
        line.BackgroundColor3 = primaryColor
        line.BorderSizePixel = 0
        line.Parent = espGroup
        
        local function updateLine()
            if not targetPlayer.Character or not targetPlayer.Character:FindFirstChild("Head") then return end
            local headPos = camera:WorldToViewportPoint(targetPlayer.Character.Head.Position)
            local screenCenter = Vector2.new(camera.ViewportSize.X / 2, camera.ViewportSize.Y)
            if headPos.Z > 0 then
                local distance = (Vector2.new(headPos.X, headPos.Y) - screenCenter).Magnitude
                local angle = math.atan2(headPos.Y - screenCenter.Y, headPos.X - screenCenter.X)
                line.Rotation = math.deg(angle)
                line.Size = UDim2.new(0, distance, 0, 2)
                line.Position = UDim2.new(0, screenCenter.X, 0, screenCenter.Y)
                line.Visible = true
            else
                line.Visible = false
            end
        end
        
        game:GetService("RunService").RenderStepped:Connect(updateLine)
        espGroup.LineUpdate = updateLine
    end
    
    if showBoxes then
        local box = Instance.new("Frame")
        box.Name = "Box"
        box.BackgroundTransparency = 0.7
        box.BackgroundColor3 = primaryColor
        box.BorderSizePixel = 1
        box.BorderColor3 = primaryColor
        box.Parent = espGroup
        
        local function updateBox()
            if not targetPlayer.Character or not targetPlayer.Character:FindFirstChild("Head") then return end
            local headPos = camera:WorldToViewportPoint(targetPlayer.Character.Head.Position)
            local rootPos = camera:WorldToViewportPoint(targetPlayer.Character:FindFirstChild("HumanoidRootPart") and targetPlayer.Character.HumanoidRootPart.Position or targetPlayer.Character.Head.Position)
            if headPos.Z > 0 and rootPos.Z > 0 then
                local height = math.abs(headPos.Y - rootPos.Y)
                local width = height * 0.5
                box.Size = UDim2.new(0, width, 0, height)
                box.Position = UDim2.new(0, headPos.X - width/2, 0, headPos.Y - height)
                box.Visible = true
            else
                box.Visible = false
            end
        end
        
        game:GetService("RunService").RenderStepped:Connect(updateBox)
        espGroup.BoxUpdate = updateBox
    end
    
    if showHealth then
        local healthBar = Instance.new("Frame")
        healthBar.Name = "HealthBar"
        healthBar.Size = UDim2.new(0, 4, 0, 0)
        healthBar.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
        healthBar.BorderSizePixel = 0
        healthBar.Parent = espGroup
        
        local function updateHealth()
            if not targetPlayer.Character or not targetPlayer.Character:FindFirstChild("Humanoid") then return end
            local humanoid = targetPlayer.Character.Humanoid
            local headPos = camera:WorldToViewportPoint(targetPlayer.Character.Head.Position)
            local rootPos = camera:WorldToViewportPoint(targetPlayer.Character:FindFirstChild("HumanoidRootPart") and targetPlayer.Character.HumanoidRootPart.Position or targetPlayer.Character.Head.Position)
            if headPos.Z > 0 and rootPos.Z > 0 then
                local height = math.abs(headPos.Y - rootPos.Y)
                local healthPercent = humanoid.Health / humanoid.MaxHealth
                healthBar.Size = UDim2.new(0, 4, 0, height * healthPercent)
                healthBar.Position = UDim2.new(0, headPos.X + 20, 0, rootPos.Y + (height * (1 - healthPercent)))
                healthBar.BackgroundColor3 = Color3.fromRGB(255 * (1 - healthPercent), 255 * healthPercent, 0)
                healthBar.Visible = true
            else
                healthBar.Visible = false
            end
        end
        
        game:GetService("RunService").RenderStepped:Connect(updateHealth)
        espGroup.HealthUpdate = updateHealth
    end
    
    if showNames then
        local nameLabel = Instance.new("TextLabel")
        nameLabel.Name = "NameLabel"
        nameLabel.Size = UDim2.new(0, 100, 0, 20)
        nameLabel.BackgroundTransparency = 1
        nameLabel.Text = targetPlayer.Name
        nameLabel.TextColor3 = textColor
        nameLabel.TextScaled = true
        nameLabel.Font = Enum.Font.GothamBold
        nameLabel.Parent = espGroup
        
        local function updateName()
            if not targetPlayer.Character or not targetPlayer.Character:FindFirstChild("Head") then return end
            local headPos = camera:WorldToViewportPoint(targetPlayer.Character.Head.Position)
            if headPos.Z > 0 then
                nameLabel.Position = UDim2.new(0, headPos.X - 50, 0, headPos.Y - 30)
                nameLabel.Visible = true
            else
                nameLabel.Visible = false
            end
        end
        
        game:GetService("RunService").RenderStepped:Connect(updateName)
        espGroup.NameUpdate = updateName
    end
    
    espGroup.Parent = screenGui
    espObjects[targetPlayer] = espGroup
end

function removeESP()
    for _, espGroup in pairs(espObjects) do
        if espGroup then espGroup:Destroy() end
    end
    espObjects = {}
end

function updateESP()
    removeESP()
    if espActive then
        for _, targetPlayer in ipairs(game.Players:GetPlayers()) do
            if targetPlayer ~= player then
                createESP(targetPlayer)
            end
        end
    end
end

-- ========== AIMBOT FUNCTIONS ==========
local aimbotRunning = false

function findBestTarget()
    if not aimbotActive then return nil end
    
    local centerScreen = Vector2.new(camera.ViewportSize.X / 2, camera.ViewportSize.Y / 2)
    local bestTarget = nil
    local bestDistance = circleRadius
    
    for _, targetPlayer in ipairs(game.Players:GetPlayers()) do
        if targetPlayer ~= player then
            if ignoreBots then
                -- Verificar se é bot (nome curto ou padrão)
                if string.len(targetPlayer.Name) <= 3 then continue end
            end
            
            if targetPlayer.Character and targetPlayer.Character:FindFirstChild("Head") then
                local head = targetPlayer.Character.Head
                local headScreenPos, onScreen = camera:WorldToViewportPoint(head.Position)
                
                if onScreen then
                    local distanceToCenter = (Vector2.new(headScreenPos.X, headScreenPos.Y) - centerScreen).Magnitude
                    
                    if distanceToCenter < bestDistance then
                        bestDistance = distanceToCenter
                        bestTarget = targetPlayer
                    end
                end
            end
        end
    end
    
    return bestTarget
end

function aimAtTarget(target)
    if not target or not target.Character or not target.Character:FindFirstChild("Head") then return false end
    
    local headPos = target.Character.Head.Position
    local targetCFrame = CFrame.new(camera.CFrame.Position, headPos)
    
    -- Movimento suave baseado na velocidade
    local step = aimSpeed / 10
    local newCFrame = camera.CFrame:Lerp(targetCFrame, step)
    camera.CFrame = newCFrame
    
    return true
end

function startAimbot()
    if aimbotRunning then return end
    aimbotRunning = true
    
    coroutine.wrap(function()
        while aimbotRunning and aimbotActive do
            local target = findBestTarget()
            if target then
                aimAtTarget(target)
            end
            game:GetService("RunService").RenderStepped:Wait()
        end
    end)()
end

function stopAimbot()
    aimbotRunning = false
    camera.CameraType = Enum.CameraType.Custom
end

-- ========== CONTAGEM DE INIMIGOS ==========
local enemyCountLabel = Instance.new("TextLabel")
enemyCountLabel.Size = UDim2.new(0, 100, 0, 40)
enemyCountLabel.Position = UDim2.new(0.02, 0, 0.85, 0)
enemyCountLabel.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
enemyCountLabel.BackgroundTransparency = 0.5
enemyCountLabel.Text = "Inimigos: 0"
enemyCountLabel.TextColor3 = primaryColor
enemyCountLabel.TextScaled = true
enemyCountLabel.Font = Enum.Font.GothamBold
enemyCountLabel.Parent = screenGui

local countCorner = Instance.new("UICorner")
countCorner.CornerRadius = UDim.new(0, 8)
countCorner.Parent = enemyCountLabel

function updateEnemyCount()
    local count = 0
    for _, targetPlayer in ipairs(game.Players:GetPlayers()) do
        if targetPlayer ~= player and targetPlayer.Character and targetPlayer.Character:FindFirstChild("Head") then
            count = count + 1
        end
    end
    enemyCountLabel.Text = "Inimigos: " .. count
end

-- Atualizar contagem a cada segundo
spawn(function()
    while true do
        updateEnemyCount()
        wait(1)
    end
end)

-- ========== UI ARRASTÁVEL ==========
local dragging = false
local dragStart, startPos

titleLabel.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = mainFrame.Position
        
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

game:GetService("UserInputService").InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragStart
        mainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

-- ========== ATUALIZAR ESP QUANDO JOGADORES ENTRAM/SAEM ==========
game.Players.PlayerAdded:Connect(function(newPlayer)
    if espActive then
        newPlayer.CharacterAdded:Connect(function()
            wait(0.5)
            createESP(newPlayer)
        end)
    end
end)

game.Players.PlayerRemoving:Connect(function(leavingPlayer)
    if espObjects[leavingPlayer] then
        espObjects[leavingPlayer]:Destroy()
        espObjects[leavingPlayer] = nil
    end
end)

-- ========== LINKS E RODAPÉ ==========
local footerFrame = Instance.new("Frame")
footerFrame.Size = UDim2.new(1, 0, 0, 35)
footerFrame.Position = UDim2.new(0, 0, 1, -35)
footerFrame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
footerFrame.BackgroundTransparency = 0.3
footerFrame.Parent = mainFrame

local discordLabel = Instance.new("TextLabel")
discordLabel.Size = UDim2.new(1, 0, 1, 0)
discordLabel.BackgroundTransparency = 1
discordLabel.Text = "https://discord.gg/Wkmv63dZ77  |  TikTok @akiracheats"
discordLabel.TextColor3 = primaryColor
discordLabel.TextScaled = true
discordLabel.Font = Enum.Font.Gotham
discordLabel.Parent = footerFrame

print("🎯 Painel FFH4X carregado com sucesso!")
print("💡 Aimbot só ativa quando inimigo entra no círculo!")
