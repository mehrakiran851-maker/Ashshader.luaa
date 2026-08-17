-- Ashish Shaders (Masterwork Edition)
-- Made by AshishFromRoblox
-- Created with zero player-mirroring for 100% physics stability and absolute performance.

local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local Lighting = game:GetService("Lighting")
local RunService = game:GetService("RunService")

local LocalPlayer = Players.LocalPlayer

-- Автоматическая зачистка остатков старых плит и хитбоксов перед запуском
local function cleanPreviousLeftovers()
    for _, item in ipairs(Workspace:GetChildren()) do
        if item.Name == "RoShade_Base" or item.Name == "RoShade_Glass" or item.Name == "Physical_Mirror_Folder" or item.Name == "Global_SSR_Mirror_Plane" then
            pcall(function() item:Destroy() end)
        end
    end
    for _, part in ipairs(Workspace:GetDescendants()) do
        if part.Name == "SSR_Reflective_Layer" then
            pcall(function() part:Destroy() end)
        end
    end
end
cleanPreviousLeftovers()

-- Состояние скрипта
local active = false
local mirrorY = 0
local wrappedParts = {}

-- Пресеты неба и RTX-освещения
local skyPresets = {
    {
        Name = "Golden Sunset (Золотой закат)",
        Time = 17.7, -- Очень низкое солнце для длинных теней
        Exposure = 0.55,
        Ambient = Color3.fromRGB(30, 20, 15),
        OutdoorAmbient = Color3.fromRGB(40, 25, 20),
        Skybox = {
            Bk = "rbxassetid://171560994",
            Dn = "rbxassetid://171561019",
            Ft = "rbxassetid://171560968",
            Lf = "rbxassetid://171561065",
            Rt = "rbxassetid://171561026",
            Up = "rbxassetid://171561009"
        }
    },
    {
        Name = "Bright Daylight (Светлый день)",
        Time = 13.0, -- Полдень
        Exposure = 0.35,
        Ambient = Color3.fromRGB(140, 140, 140), 
        OutdoorAmbient = Color3.fromRGB(220, 220, 220),
        Skybox = nil -- Стандартное красивое небо Roblox
    },
    {
        Name = "Purple Nebula (Фиолетовый космос)",
        Time = 0, -- Полночь
        Exposure = 0.7,
        Ambient = Color3.fromRGB(20, 10, 25),
        OutdoorAmbient = Color3.fromRGB(25, 15, 35),
        Skybox = {
            Bk = "rbxassetid://171410628",
            Dn = "rbxassetid://171410649",
            Ft = "rbxassetid://171410620",
            Lf = "rbxassetid://171410666",
            Rt = "rbxassetid://171410657",
            Up = "rbxassetid://171410636"
        }
    },
    {
        Name = "Cyberpunk Red (Красный киберпанк)",
        Time = 18.0, -- Поздний закат
        Exposure = 0.6,
        Ambient = Color3.fromRGB(35, 10, 15),
        OutdoorAmbient = Color3.fromRGB(45, 15, 20),
        Skybox = {
            Bk = "rbxassetid://12064107",
            Dn = "rbxassetid://12064107",
            Ft = "rbxassetid://12064107",
            Lf = "rbxassetid://12064107",
            Rt = "rbxassetid://12064107",
            Up = "rbxassetid://12064107"
        }
    }
}
local currentPresetIndex = 1

-- UI Setup
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "AshishShadersGui_v10"
ScreenGui.ResetOnSpawn = false

local success, err = pcall(function()
    ScreenGui.Parent = game:GetService("CoreGui")
end)
if not success then
    ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 320, 0, 160)
MainFrame.Position = UDim2.new(0.5, -160, 0.5, -80)
MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Parent = ScreenGui

local Corner = Instance.new("UICorner")
Corner.CornerRadius = UDim.new(0, 10)
Corner.Parent = MainFrame

local UIListLayout = Instance.new("UIListLayout")
UIListLayout.Parent = MainFrame
UIListLayout.SortOrder = Enum.SortOrder.LayoutOrder
UIListLayout.Padding = UDim.new(0, 10)
UIListLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center

-- Заголовок меню
local Title = Instance.new("TextLabel")
Title.Name = "Title"
Title.Size = UDim2.new(1, 0, 0, 45)
Title.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
Title.BorderSizePixel = 0
Title.Text = "Ashish Shaders v10.0"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.TextSize = 15
Title.Font = Enum.Font.SourceSansBold
Title.LayoutOrder = 0
Title.Parent = MainFrame

local TitleCorner = Instance.new("UICorner")
TitleCorner.CornerRadius = UDim.new(0, 10)
TitleCorner.Parent = Title

local CloseButton = Instance.new("TextButton")
CloseButton.Name = "CloseButton"
CloseButton.Size = UDim2.new(0, 30, 0, 30)
CloseButton.Position = UDim2.new(1, -38, 0, 7)
CloseButton.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
CloseButton.Text = "X"
CloseButton.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseButton.TextSize = 14
CloseButton.Font = Enum.Font.SourceSansBold
CloseButton.Parent = Title

local CBCorner = Instance.new("UICorner")
CBCorner.CornerRadius = UDim.new(0, 6)
CBCorner.Parent = CloseButton

-- Очистка глянца
local function clearReflections()
    for part, clone in pairs(wrappedParts) do
        pcall(function() if clone then clone:Destroy() end end)
    end
    table.clear(wrappedParts)
end

CloseButton.MouseButton1Click:Connect(function()
    active = false
    pcall(function()
        if Workspace:FindFirstChild("RoShade_Glass") then Workspace.RoShade_Glass:Destroy() end
        if Workspace:FindFirstChild("RoShade_Base") then Workspace.RoShade_Base:Destroy() end
        if Workspace:FindFirstChild("Global_SSR_Mirror_Plane") then Workspace.Global_SSR_Mirror_Plane:Destroy() end
    end)
    clearReflections()
    ScreenGui:Destroy()
end)

-- Определение высоты пола под ногами с глубоким Raycast (150 блоков)
local function updateFloorHeight()
    local character = LocalPlayer.Character
    if not character then return end
    local root = character:FindFirstChild("HumanoidRootPart")
    if not root then return end
    
    local raycastParams = RaycastParams.new()
    raycastParams.FilterType = Enum.RaycastFilterType.Exclude
    raycastParams.FilterDescendantsInstances = {character, Workspace:FindFirstChild("RoShade_Glass")}
    
    local result = Workspace:Raycast(root.Position, Vector3.new(0, -150, 0), raycastParams)
    if result then
        mirrorY = result.Position.Y
        local distanceToGround = math.abs(root.Position.Y - mirrorY)
        
        if distanceToGround > 35 then
            if basePart then basePart.Transparency = 1 end
        else
            if basePart then basePart.Transparency = 5 end
        end
    else
        if basePart then basePart.Transparency = 1 end
    end
end

-- Создание ГИГАНТСКОГО невидимого Glass-зеркала под ногами на траве
local basePart
local function updateFloor()
    if not active then return end
    if not basePart or not basePart.Parent then
        basePart = Instance.new("Part")
        basePart.Name = "RoShade_Glass"
        basePart.Size = Vector3.new(1000, 0.1, 1000)
        basePart.Material = Enum.Material.Glass
        basePart.Transparency = 5 
        basePart.Anchored = true
        basePart.CanCollide = false
        basePart.CanTouch = false
        basePart.CanQuery = false
        basePart.CastShadow = false
        
        local hl = Instance.new("Highlight")
        hl.Name = "SSR_Highlight"
        hl.FillTransparency = 1
        hl.OutlineTransparency = 1
        hl.Parent = basePart
        
        basePart.Parent = Workspace
    end
end

-- Безопасная проверка: является ли деталь частью персонажа любого игрока на сервере
local function isCharacterPart(part)
    local parent = part.Parent
    while parent and parent ~= Workspace do
        if parent:IsA("Model") then
            if parent:FindFirstChildOfClass("Humanoid") or Players:GetPlayerFromCharacter(parent) or Players:FindFirstChild(parent.Name) then
                return true
            end
        end
        parent = parent.Parent
    end
    return false
end

-- Оборачивание платформ в оригинальное Glass-стекло (БЕЗ лимита Highlights!)
local function wrapPart(part)
    if not part:IsA("BasePart") then return end
    if part.Transparency >= 1 then return end
    if part.Name == "RoShade_Glass" or part.Name == "SSR_Reflective_Layer" then return end
    if part:FindFirstChild("SSR_Reflective_Layer") then return end
    if part.Name == "Terrain" then return end
    
    if isCharacterPart(part) then return end
    
    pcall(function()
        local oldArchivable = part.Archivable
        part.Archivable = true
        local clone = part:Clone()
        part.Archivable = oldArchivable
        
        for _, child in ipairs(clone:GetChildren()) do
            child:Destroy()
        end
        
        clone.Name = "SSR_Reflective_Layer"
        clone.Material = Enum.Material.Glass
        clone.Transparency = 4
        clone.CanCollide = false
        clone.CanTouch = false
        clone.CanQuery = false
        clone.CastShadow = false
        
        if clone:IsA("MeshPart") then
            clone.TextureID = ""
        end
        
        clone.Size = part.Size + Vector3.new(0.015, 0.015, 0.015)
        clone.CFrame = part.CFrame
        
        local hl = Instance.new("Highlight")
        hl.Name = "SSR_Highlight"
        hl.FillTransparency = 1
        hl.OutlineTransparency = 1
        hl.Parent = clone
        
        clone.Parent = part
        wrappedParts[part] = clone
    end)
end

-- Оптимизированный фоновый сканер карты (оборачивает только БЛИЖАЙШИЕ объекты в радиусе 55 блоков)
task.spawn(function()
    while task.wait(1.5) do
        if not active then continue end
        local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
        if root then
            for part, clone in pairs(wrappedParts) do
                if part and part.Parent then
                    local dist = (part.Position - root.Position).Magnitude
                    if dist > 60 then
                        pcall(function() clone:Destroy() end)
                        wrappedParts[part] = nil
                    end
                else
                    wrappedParts[part] = nil
                end
            end
            
            local count = 0
            for _, descendant in ipairs(Workspace:GetDescendants()) do
                if not active then break end
                if descendant:IsA("BasePart") then
                    local dist = (descendant.Position - root.Position).Magnitude
                    if dist <= 55 then
                        wrapPart(descendant)
                    end
                end
                count = count + 1
                if count % 150 == 0 then
                    task.wait()
                end
            end
        end
    end
end)

-- Динамическое покрытие новых появляющихся деталей карты
local workspaceConnection
workspaceConnection = Workspace.DescendantAdded:Connect(function(part)
    if not active then return end
    task.wait(0.5)
    pcall(function()
        wrapPart(part)
    end)
end)

-- Настройка неба и эффектов RTX
local function applySkyPreset(preset)
    local sky = Lighting:FindFirstChildOfClass("Sky")
    
    if preset.Skybox then
        if not sky then
            sky = Instance.new("Sky")
            sky.Parent = Lighting
        end
        sky.SkyboxBk = preset.Skybox.Bk
        sky.SkyboxDn = preset.Skybox.Dn
        sky.SkyboxFt = preset.Skybox.Ft
        sky.SkyboxLf = preset.Skybox.Lf
        sky.SkyboxRt = preset.Skybox.Rt
        sky.SkyboxUp = preset.Skybox.Up
    else
        if sky then sky:Destroy() end
    end
    
    Lighting.ClockTime = preset.Time
    Lighting.ExposureCompensation = preset.Exposure
    Lighting.Ambient = preset.Ambient
    Lighting.OutdoorAmbient = preset.OutdoorAmbient
    Lighting.GlobalShadows = true
    
    local isDay = preset.Name:find("Daylight")
    
    local bloom = Lighting:FindFirstChild("RoShade_Bloom") or Instance.new("BloomEffect")
    bloom.Name = "RoShade_Bloom"
    bloom.Intensity = isDay and 0.5 or 1.3
    bloom.Size = isDay and 15 or 26
    bloom.Threshold = 0.8
    bloom.Parent = Lighting
    
    local cc = Lighting:FindFirstChild("RoShade_CC") or Instance.new("ColorCorrectionEffect")
    cc.Name = "RoShade_CC"
    cc.Contrast = isDay and 0.12 or 0.22
    cc.Saturation = isDay and 0.15 or 0.25
    cc.TintColor = Color3.fromRGB(255, 255, 255)
    cc.Parent = Lighting
    
    local sunRays = Lighting:FindFirstChild("RoShade_SunRays") or Instance.new("SunRaysEffect")
    sunRays.Name = "RoShade_SunRays"
    sunRays.Intensity = isDay and 0.1 or 0.25
    sunRays.Spread = 0.75
    sunRays.Parent = Lighting
    
    local dof = Lighting:FindFirstChild("RoShade_DOF") or Instance.new("DepthOfFieldEffect")
    dof.Name = "RoShade_DOF"
    dof.FarIntensity = 0.15
    dof.FocusDistance = 35
    dof.InFocusRadius = 25
    dof.NearIntensity = 0
    dof.Parent = Lighting
end

-- Постоянный принудительный форс параметров Lighting каждый кадр
local renderConnection
renderConnection = RunService.RenderStepped:Connect(function()
    if not active then return end
    
    updateFloorHeight()
    updateFloor()
    
    local character = LocalPlayer.Character
    local root = character and character:FindFirstChild("HumanoidRootPart")
    if root and basePart then
        basePart.Position = Vector3.new(root.Position.X, mirrorY + 0.1, root.Position.Z)
    end
    
    pcall(function()
        local preset = skyPresets[currentPresetIndex]
        if preset then
            Lighting.ClockTime = preset.Time
            Lighting.ExposureCompensation = preset.Exposure
            Lighting.Ambient = preset.Ambient
            Lighting.OutdoorAmbient = preset.OutdoorAmbient
            Lighting.GlobalShadows = true
        end
    end)
end)

-- UI Buttons
local function styleButton(btn)
    local uic = Instance.new("UICorner")
    uic.CornerRadius = UDim.new(0, 6)
    uic.Parent = btn
    btn.Size = UDim2.new(0.9, 0, 0, 42)
    btn.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.TextSize = 14
    btn.Font = Enum.Font.SourceSans
end

local RefBtn = Instance.new("TextButton")
RefBtn.Text = "1. Enable Ashish Shaders (Auto)"
RefBtn.LayoutOrder = 1
styleButton(RefBtn)
RefBtn.Parent = MainFrame

local SkyBtn = Instance.new("TextButton")
SkyBtn.Text = "2. Change Skybox: Golden Sunset"
SkyBtn.LayoutOrder = 2
styleButton(SkyBtn)
SkyBtn.Parent = MainFrame

-- Слушатели кнопок
RefBtn.MouseButton1Click:Connect(function()
    active = not active
    if active then
        RefBtn.BackgroundColor3 = Color3.fromRGB(0, 120, 0)
        RefBtn.Text = "Ashish Shaders: ACTIVE"
        updateFloorHeight()
        updateFloor()
        applySkyPreset(skyPresets[currentPresetIndex])
    else
        RefBtn.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
        RefBtn.Text = "1. Enable Ashish Shaders (Auto)"
        if basePart then basePart:Destroy() basePart = nil end
        clearReflections()
    end
end)

SkyBtn.MouseButton1Click:Connect(function()
    currentPresetIndex = (currentPresetIndex % #skyPresets) + 1
    local preset = skyPresets[currentPresetIndex]
    SkyBtn.Text = "2. Change Skybox: " .. preset.Name
    if active then
        applySkyPreset(preset)
    end
end)
