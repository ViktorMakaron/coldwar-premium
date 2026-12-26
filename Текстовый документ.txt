--[[
    COLD WAR — PREMIUM EXPLOIT
    Executor: Velocity / Xeno / Volkano
    Все функции включены по умолчанию, GUI — только для управления.
]]

-- ============================================================
--  СЕРВИСЫ
-- ============================================================
local Players           = game:GetService("Players")
local RunService        = game:GetService("RunService")
local TweenService      = game:GetService("TweenService")
local UserInputService  = game:GetService("UserInputService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local CoreGui           = game:GetService("CoreGui")
local Workspace         = workspace

local LocalPlayer = Players.LocalPlayer
local Camera      = Workspace.CurrentCamera

-- ============================================================
--  КОНФИГ
-- ============================================================
local Config = {
    ESP = {
        Enabled      = true,
        BoxColor     = Color3.fromRGB(255, 60, 60),
        OutlineColor = Color3.fromRGB(255, 0, 0),
        OutlineSize  = 2,
        ShowName     = true,
        ShowDistance = true,
        MaxDistance  = 500,
    },
    Chams = {
        Enabled      = true,
        Transparency = 0.4,
        Color        = Color3.fromRGB(255, 50, 50),
    },
    Speed = {
        Enabled = true,
        Value   = 30,
    },
    NoRecoil = {
        Enabled = true,
    },
    AutoHeadshot = {
        Enabled = true,
        Radius  = 150,
        Delay   = 0.05,
    },
    KillAura = {
        Enabled = true,
        Radius  = 20,
        Damage  = 1000,
        Delay   = 0.1,
    },
    Teleport = {
        Points = {
            Spawn  = Vector3.new(0,    5,    0),
            Base_A = Vector3.new(120,  5,   80),
            Base_B = Vector3.new(-120, 5,   80),
            Base_C = Vector3.new(120,  5,  -80),
            Base_D = Vector3.new(-120, 5,  -80),
            Base_E = Vector3.new(200,  5,  200),
            Base_F = Vector3.new(-200, 5,  200),
            Base_G = Vector3.new(200,  5, -200),
            Base_H = Vector3.new(-200, 5, -200),
            Base_I = Vector3.new(0,    5,  250),
            Base_J = Vector3.new(0,    5, -250),
        },
    },
    InfiniteAmmo = {
        Enabled = true,
    },
    Money = {
        Enabled = true,
        Amount  = 999999,
        Delay   = 5,
    },
    FOV = {
        Enabled = true,
        Value   = 120,
    },
    AntiAFK = {
        Enabled = true,
        Delay   = 30,
    },
    NoPing = {
        Enabled = true,
    },
}

-- ============================================================
--  СОСТОЯНИЕ
-- ============================================================
local State = {
    Character     = nil,
    ESPObjects    = {},   -- [character] = {billboard, distLabel, highlight}
    ChamsObjects  = {},   -- [character] = true
    Connections   = {},
    Threads       = {},
    Running       = true,
}

-- ============================================================
--  УТИЛИТЫ
-- ============================================================
local function SafeCall(fn, ...)
    local ok, err = pcall(fn, ...)
    if not ok then
        -- тихо игнорируем, чтобы не спамить консоль
    end
    return ok
end

local function GetHumanoid(character)
    if not character then return nil end
    return character:FindFirstChildOfClass("Humanoid")
end

local function IsEnemy(player)
    if not player or player == LocalPlayer then return false end
    local lpTeam = LocalPlayer.Team
    local pTeam  = player.Team
    if lpTeam and pTeam then
        return lpTeam ~= pTeam
    end
    return true
end

local function GetRemoteEvent(names)
    for _, name in ipairs(names) do
        local r = LocalPlayer:FindFirstChild(name)
        if r and r:IsA("RemoteEvent") then return r end
        r = ReplicatedStorage:FindFirstChild(name)
        if r and r:IsA("RemoteEvent") then return r end
    end
    return nil
end

-- ============================================================
--  ESP
-- ============================================================
local function DestroyESP(character)
    local data = State.ESPObjects[character]
    if data then
        SafeCall(function()
            if data.billboard then data.billboard:Destroy() end
            if data.highlight then data.highlight:Destroy() end
        end)
        State.ESPObjects[character] = nil
    end
end

local function CreateESP(character)
    if not Config.ESP.Enabled then return end
    if State.ESPObjects[character] then return end
    local root = character:FindFirstChild("HumanoidRootPart")
    if not root then return end

    -- Highlight (рамка)
    local highlight = Instance.new("Highlight")
    highlight.Name = "CW_ESP_HL"
    highlight.FillTransparency = 1
    highlight.OutlineColor = Config.ESP.OutlineColor
    highlight.OutlineTransparency = 0
    highlight.OutlineSize = Config.ESP.OutlineSize
    highlight.Adornee = character
    highlight.Parent = character

    -- Billboard
    local billboard = Instance.new("BillboardGui")
    billboard.Name = "CW_ESP"
    billboard.Size = UDim2.new(0, 220, 0, 46)
    billboard.StudsOffset = Vector3.new(0, 3.2, 0)
    billboard.AlwaysOnTop = true
    billboard.Adornee = root
    billboard.Parent = root

    local nameLabel = Instance.new("TextLabel")
    nameLabel.Size = UDim2.new(1, 0, 0.55, 0)
    nameLabel.BackgroundTransparency = 1
    nameLabel.TextColor3 = Config.ESP.BoxColor
    nameLabel.TextStrokeTransparency = 0
    nameLabel.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
    nameLabel.Font = Enum.Font.GothamBold
    nameLabel.TextSize = 14
    nameLabel.Text = character.Name
    nameLabel.Parent = billboard

    local distLabel = Instance.new("TextLabel")
    distLabel.Size = UDim2.new(1, 0, 0.45, 0)
    distLabel.Position = UDim2.new(0, 0, 0.55, 0)
    distLabel.BackgroundTransparency = 1
    distLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    distLabel.TextStrokeTransparency = 0
    distLabel.Font = Enum.Font.Gotham
    distLabel.TextSize = 12
    distLabel.Text = "0m"
    distLabel.Parent = billboard

    State.ESPObjects[character] = {
        billboard = billboard,
        distLabel = distLabel,
        highlight = highlight,
    }
end

local function UpdateESPDistances()
    local char = State.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    for character, data in pairs(State.ESPObjects) do
        if character.Parent and data.distLabel then
            local hrp = character:FindFirstChild("HumanoidRootPart")
            if hrp then
                local dist = (hrp.Position - root.Position).Magnitude
                data.distLabel.Text = string.format("%.0fm", dist)
                data.billboard.Enabled = dist <= Config.ESP.MaxDistance
            end
        end
    end
end

-- ============================================================
--  CHAMS
-- ============================================================
local function DestroyChams(character)
    if State.ChamsObjects[character] then
        State.ChamsObjects[character] = nil
    end
end

local function CreateChams(character)
    if not Config.Chams.Enabled then return end
    if State.ChamsObjects[character] then return end
    for _, part in ipairs(character:GetDescendants()) do
        if part:IsA("MeshPart") or part:IsA("BasePart") then
            SafeCall(function()
                part.Transparency = Config.Chams.Transparency
                part.Color = Config.Chams.Color
            end)
        end
    end
    State.ChamsObjects[character] = true
end

-- ============================================================
--  SPEED
-- ============================================================
local function ApplySpeed(character)
    if not Config.Speed.Enabled then return end
    local hum = GetHumanoid(character)
    if hum then
        SafeCall(function() hum.WalkSpeed = Config.Speed.Value end)
    end
end

-- ============================================================
--  NO RECOIL
-- ============================================================
local function SetupNoRecoil()
    if not Config.NoRecoil.Enabled then return end
    local remote = GetRemoteEvent({"Shoot", "Fire", "WeaponFire", "GunFire"})
    if remote then
        table.insert(State.Connections, remote.OnClientEvent:Connect(function(...)
            if not Config.NoRecoil.Enabled then return end
            -- обнуляем первый Vector3-аргумент (recoil)
            local args = {...}
            for i, v in ipairs(args) do
                if typeof(v) == "Vector3" then
                    args[i] = Vector3.zero
                end
            end
        end))
    end
end

-- ============================================================
--  AUTO HEADSHOT
-- ============================================================
local function StartAutoHeadshot()
    task.spawn(function()
        while State.Running do
            task.wait(Config.AutoHeadshot.Delay)
            if not Config.AutoHeadshot.Enabled then continue end
            local char = State.Character
            local root = char and char:FindFirstChild("HumanoidRootPart")
            if not root then continue end

            local bestTarget, bestDist = nil, Config.AutoHeadshot.Radius
            for _, player in ipairs(Players:GetPlayers()) do
                if IsEnemy(player) and player.Character then
                    local head = player.Character:FindFirstChild("Head")
                    if head then
                        local d = (head.Position - root.Position).Magnitude
                        if d < bestDist then
                            bestDist = d
                            bestTarget = head
                        end
                    end
                end
            end

            if bestTarget then
                SafeCall(function()
                    Camera.CFrame = CFrame.LookAt(Camera.CFrame.Position, bestTarget.Position)
                end)
            end
        end
    end)
end

-- ============================================================
--  KILL AURA
-- ============================================================
local function StartKillAura()
    task.spawn(function()
        while State.Running do
            task.wait(Config.KillAura.Delay)
            if not Config.KillAura.Enabled then continue end
            local char = State.Character
            local root = char and char:FindFirstChild("HumanoidRootPart")
            if not root then continue end

            for _, player in ipairs(Players:GetPlayers()) do
                if IsEnemy(player) and player.Character then
                    local hrp = player.Character:FindFirstChild("HumanoidRootPart")
                    local hum = GetHumanoid(player.Character)
                    if hrp and hum then
                        local d = (hrp.Position - root.Position).Magnitude
                        if d <= Config.KillAura.Radius then
                            SafeCall(function() hum:TakeDamage(Config.KillAura.Damage) end)
                        end
                    end
                end
            end
        end
    end)
end

-- ============================================================
--  TELEPORT
-- ============================================================
local function TeleportTo(pointName)
    local char = State.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    local pos  = Config.Teleport.Points[pointName]
    if root and pos then
        SafeCall(function() root.CFrame = CFrame.new(pos) end)
    end
end
_G.CW_Teleport = TeleportTo

-- ============================================================
--  INFINITE AMMO
-- ============================================================
local function SetupInfiniteAmmo()
    if not Config.InfiniteAmmo.Enabled then return end
    local remote = GetRemoteEvent({"Reload", "AmmoUpdate", "Ammo"})
    if remote then
        table.insert(State.Connections, remote.OnClientEvent:Connect(function(ammo, maxAmmo)
            if not Config.InfiniteAmmo.Enabled then return end
            if typeof(ammo) == "number" and typeof(maxAmmo) == "number" then
                ammo = maxAmmo
            end
        end))
    end
end

-- ============================================================
--  MONEY
-- ============================================================
local function StartMoney()
    task.spawn(function()
        while State.Running do
            task.wait(Config.Money.Delay)
            if not Config.Money.Enabled then continue end
            for _, name in ipairs({"GiveMoney", "AddCredits", "Money", "Credits"}) do
                local remote = GetRemoteEvent({name})
                if remote then
                    SafeCall(function() remote:FireServer(Config.Money.Amount) end)
                end
            end
        end
    end)
end

-- ============================================================
--  FOV
-- ============================================================
local function ApplyFOV()
    if not Config.FOV.Enabled then return end
    SafeCall(function() Camera.FieldOfView = Config.FOV.Value end)
end

-- ============================================================
--  ANTI-AFK
-- ============================================================
local function StartAntiAFK()
    task.spawn(function()
        while State.Running do
            task.wait(Config.AntiAFK.Delay)
            if not Config.AntiAFK.Enabled then continue end
            for _, name in ipairs({"Heartbeat", "Alive", "AntiAFK"}) do
                local remote = GetRemoteEvent({name})
                if remote then
                    SafeCall(function() remote:FireServer(os.time()) end)
                end
            end
        end
    end)
end

-- ============================================================
--  NO PING
-- ============================================================
local function SetupNoPing()
    if not Config.NoPing.Enabled then return end
    local network = game:GetService("NetworkClient")
    if network then
        SafeCall(function() network:SetOutgoingKBPSLimit(math.huge) end)
    end
    -- Патч метатаблицы для Ping (если доступен)
    local ok, mt = pcall(getrawmetatable, game)
    if ok and mt and mt.__index then
        local oldIndex = mt.__index
        SafeCall(function()
            setreadonly(mt, false)
            mt.__index = newcclosure(function(self, key)
                if key == "Ping" then return 1 end
                return oldIndex(self, key)
            end)
            setreadonly(mt, true)
        end)
    end
end

-- ============================================================
--  ОБРАБОТКА ПЕРСОНАЖА
-- ============================================================
local function CleanupCharacter(character)
    DestroyESP(character)
    DestroyChams(character)
end

local function OnCharacterAdded(character)
    State.Character = character
    local hum = GetHumanoid(character)
    if hum then
        table.insert(State.Connections, hum.Died:Connect(function()
            CleanupCharacter(character)
        end))
    end
    task.wait(0.5)
    ApplySpeed(character)
    ApplyFOV()
end

-- ============================================================
--  ОБРАБОТКА ИГРОКОВ
-- ============================================================
local function OnPlayerAdded(player)
    if not IsEnemy(player) then return end
    player.CharacterAdded:Connect(function(character)
        task.wait(0.5)
        if IsEnemy(player) then
            CreateESP(character)
            CreateChams(character)
        end
    end)
    if player.Character then
        task.wait(0.5)
        if IsEnemy(player) then
            CreateESP(player.Character)
            CreateChams(player.Character)
        end
    end
end

-- ============================================================
--  ЗАПУСК ФУНКЦИЙ
-- ============================================================
local function InitFunctions()
    SetupNoRecoil()
    SetupInfiniteAmmo()
    SetupNoPing()
    StartAutoHeadshot()
    StartKillAura()
    StartMoney()
    StartAntiAFK()

    -- Обновление дистанций ESP
    task.spawn(function()
        while State.Running do
            task.wait(0.2)
            UpdateESPDistances()
        end
    end)

    -- Подписка на своего персонажа
    LocalPlayer.CharacterAdded:Connect(OnCharacterAdded)
    if LocalPlayer.Character then
        OnCharacterAdded(LocalPlayer.Character)
    end

    -- Подписка на всех игроков
    for _, p in ipairs(Players:GetPlayers()) do
        OnPlayerAdded(p)
    end
    Players.PlayerAdded:Connect(OnPlayerAdded)
    Players.PlayerRemoving:Connect(function(p)
        if p.Character then CleanupCharacter(p.Character) end
    end)
end

-- ============================================================
--  GUI — PREMIUM
-- ============================================================
local function BuildGUI()
    -- Удаляем старый
    local old = CoreGui:FindFirstChild("CW_PremiumGUI")
    if old then old:Destroy() end

    -- Цвета (Dracula-тема)
    local C = {
        bg        = Color3.fromRGB(30, 32, 40),
        bg2       = Color3.fromRGB(38, 41, 51),
        bg3       = Color3.fromRGB(45, 48, 60),
        accent    = Color3.fromRGB(189, 147, 249),
        accent2   = Color3.fromRGB(255, 85, 85),
        text      = Color3.fromRGB(240, 240, 245),
        subtext   = Color3.fromRGB(160, 165, 180),
        stroke    = Color3.fromRGB(60, 64, 78),
        green     = Color3.fromRGB(80, 250, 123),
        red       = Color3.fromRGB(255, 85, 85),
    }

    -- Фон
    local gui = Instance.new("ScreenGui")
    gui.Name = "CW_PremiumGUI"
    gui.ResetOnSpawn = false
    gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    gui.Parent = CoreGui

    -- Главный контейнер
    local main = Instance.new("Frame")
    main.Name = "Main"
    main.Size = UDim2.new(0, 560, 0, 420)
    main.Position = UDim2.new(0.5, -280, 0.5, -210)
    main.BackgroundColor3 = C.bg
    main.BorderSizePixel = 0
    main.ClipsDescendants = true
    main.Parent = gui

    local mainCorner = Instance.new("UICorner")
    mainCorner.CornerRadius = UDim.new(0, 12)
    mainCorner.Parent = main

    local mainStroke = Instance.new("UIStroke")
    mainStroke.Color = C.stroke
    mainStroke.Thickness = 1
    mainStroke.Parent = main

    -- Тень
    local shadow = Instance.new("ImageLabel")
    shadow.Name = "Shadow"
    shadow.AnchorPoint = Vector2.new(0.5, 0.5)
    shadow.Position = UDim2.new(0.5, 0, 0.5, 0)
    shadow.Size = UDim2.new(1, 40, 1, 40)
    shadow.BackgroundTransparency = 1
    shadow.Image = "rbxassetid://5028857084"
    shadow.ImageColor3 = Color3.fromRGB(0, 0, 0)
    shadow.ImageTransparency = 0.6
    shadow.ZIndex = -1
    shadow.Parent = main

    -- Топбар
    local topbar = Instance.new("Frame")
    topbar.Name = "Topbar"
    topbar.Size = UDim2.new(1, 0, 0, 44)
    topbar.BackgroundColor3 = C.bg2
    topbar.BorderSizePixel = 0
    topbar.Parent = main

    local topbarCorner = Instance.new("UICorner")
    topbarCorner.CornerRadius = UDim.new(0, 12)
    topbarCorner.Parent = topbar

    -- Заголовок
    local title = Instance.new("TextLabel")
    title.Size = UDim2.new(0, 200, 1, 0)
    title.Position = UDim2.new(0, 16, 0, 0)
    title.BackgroundTransparency = 1
    title.Text = "COLD WAR  •  PREMIUM"
    title.TextColor3 = C.text
    title.Font = Enum.Font.GothamBold
    title.TextSize = 14
    title.TextXAlignment = Enum.TextXAlignment.Left
    title.Parent = topbar

    -- Точка статуса
    local statusDot = Instance.new("Frame")
    statusDot.Size = UDim2.new(0, 8, 0, 8)
    statusDot.Position = UDim2.new(0, 220, 0.5, -4)
    statusDot.BackgroundColor3 = C.green
    statusDot.BorderSizePixel = 0
    statusDot.Parent = topbar
    local sdCorner = Instance.new("UICorner")
    sdCorner.CornerRadius = UDim.new(1, 0)
    sdCorner.Parent = statusDot

    -- Кнопка закрытия
    local closeBtn = Instance.new("TextButton")
    closeBtn.Size = UDim2.new(0, 30, 0, 30)
    closeBtn.Position = UDim2.new(1, -40, 0.5, -15)
    closeBtn.BackgroundColor3 = C.bg3
    closeBtn.BorderSizePixel = 0
    closeBtn.Text = "✕"
    closeBtn.TextColor3 = C.text
    closeBtn.Font = Enum.Font.GothamBold
    closeBtn.TextSize = 14
    closeBtn.Parent = topbar
    local cbCorner = Instance.new("UICorner")
    cbCorner.CornerRadius = UDim.new(0, 8)
    cbCorner.Parent = closeBtn

    -- Кнопка сворачивания
    local minBtn = Instance.new("TextButton")
    minBtn.Size = UDim2.new(0, 30, 0, 30)
    minBtn.Position = UDim2.new(1, -76, 0.5, -15)
    minBtn.BackgroundColor3 = C.bg3
    minBtn.BorderSizePixel = 0
    minBtn.Text = "−"
    minBtn.TextColor3 = C.text
    minBtn.Font = Enum.Font.GothamBold
    minBtn.TextSize = 16
    minBtn.Parent = topbar
    local mbCorner = Instance.new("UICorner")
    mbCorner.CornerRadius = UDim.new(0, 8)
    mbCorner.Parent = minBtn

    -- Контент
    local content = Instance.new("Frame")
    content.Name = "Content"
    content.Size = UDim2.new(1, 0, 1, -44)
    content.Position = UDim2.new(0, 0, 0, 44)
    content.BackgroundTransparency = 1
    content.Parent = main

    -- Сайдбар (вкладки)
    local sidebar = Instance.new("Frame")
    sidebar.Name = "Sidebar"
    sidebar.Size = UDim2.new(0, 140, 1, 0)
    sidebar.BackgroundColor3 = C.bg2
    sidebar.BorderSizePixel = 0
    sidebar.Parent = content

    local sidebarLayout = Instance.new("UIListLayout")
    sidebarLayout.Padding = UDim.new(0, 6)
    sidebarLayout.SortOrder = Enum.SortOrder.LayoutOrder
    sidebarLayout.Parent = sidebar

    local sidebarPad = Instance.new("UIPadding")
    sidebarPad.PaddingTop = UDim.new(0, 10)
    sidebarPad.PaddingLeft = UDim.new(0, 10)
    sidebarPad.PaddingRight = UDim.new(0, 10)
    sidebarPad.Parent = sidebar

    -- Правая панель
    local panel = Instance.new("Frame")
    panel.Name = "Panel"
    panel.Size = UDim2.new(1, -140, 1, 0)
    panel.Position = UDim2.new(0, 140, 0, 0)
    panel.BackgroundColor3 = C.bg
    panel.BorderSizePixel = 0
    panel.Parent = content

    local panelPad = Instance.new("UIPadding")
    panelPad.PaddingTop = UDim.new(0, 12)
    panelPad.PaddingLeft = UDim.new(0, 14)
    panelPad.PaddingRight = UDim.new(0, 14)
    panelPad.PaddingBottom = UDim.new(0, 12)
    panelPad.Parent = panel

    local panelLayout = Instance.new("UIListLayout")
    panelLayout.Padding = UDim.new(0, 8)
    panelLayout.SortOrder = Enum.SortOrder.LayoutOrder
    panelLayout.Parent = panel

    -- Страницы
    local pages = {}
    local function CreatePage(name)
        local page = Instance.new("Frame")
        page.Name = name
        page.Size = UDim2.new(1, 0, 1, 0)
        page.BackgroundTransparency = 1
        page.Visible = false
        page.Parent = panel
        local layout = Instance.new("UIListLayout")
        layout.Padding = UDim.new(0, 8)
        layout.SortOrder = Enum.SortOrder.LayoutOrder
        layout.Parent = page
        pages[name] = page
        return page
    end

    -- Вкладки
    local tabs = {
        {"ESP",         "👁"},
        {"Chams",       "🎨"},
        {"Movement",    "🏃"},
        {"Combat",      "⚔"},
        {"Ammo",        "🔫"},
        {"Economy",     "💰"},
        {"Teleport",    "🌐"},
        {"Misc",        "⚙"},
    }

    local tabButtons = {}
    local function ShowPage(name)
        for n, p in pairs(pages) do
            p.Visible = (n == name)
        end
        for n, b in pairs(tabButtons) do
            local isActive = (n == name)
            TweenService:Create(b, TweenInfo.new(0.18, Enum.EasingStyle.Quad), {
                BackgroundColor3 = isActive and C.accent or C.bg3,
            }):Play()
            TweenService:Create(b, TweenInfo.new(0.18, Enum.EasingStyle.Quad), {
                TextColor3 = isActive and Color3.fromRGB(20, 20, 30) or C.text,
            }):Play()
        end
    end

    for i, tab in ipairs(tabs) do
        local name, icon = tab[1], tab[2]
        CreatePage(name)

        local btn = Instance.new("TextButton")
        btn.Name = name
        btn.Size = UDim2.new(1, 0, 0, 34)
        btn.BackgroundColor3 = C.bg3
        btn.BorderSizePixel = 0
        btn.Text = "  " .. icon .. "  " .. name
        btn.TextColor3 = C.text
        btn.Font = Enum.Font.GothamMedium
        btn.TextSize = 13
        btn.TextXAlignment = Enum.TextXAlignment.Left
        btn.AutoButtonColor = false
        btn.LayoutOrder = i
        btn.Parent = sidebar

        local bc = Instance.new("UICorner")
        bc.CornerRadius = UDim.new(0, 8)
        bc.Parent = btn

        -- Hover-эффект
        btn.MouseEnter:Connect(function()
            if pages[name].Visible then return end
            TweenService:Create(btn, TweenInfo.new(0.15), {
                BackgroundColor3 = C.bg2,
            }):Play()
        end)
        btn.MouseLeave:Connect(function()
            if pages[name].Visible then return end
            TweenService:Create(btn, TweenInfo.new(0.15), {
                BackgroundColor3 = C.bg3,
            }):Play()
        end)

        btn.MouseButton1Click:Connect(function()
            ShowPage(name)
        end)

        tabButtons[name] = btn
    end

    -- ---------- Хелперы элементов ----------
    local function MakeLabel(page, text)
        local lbl = Instance.new("TextLabel")
        lbl.Size = UDim2.new(1, 0, 0, 22)
        lbl.BackgroundTransparency = 1
        lbl.Text = text
        lbl.TextColor3 = C.subtext
        lbl.Font = Enum.Font.GothamMedium
        lbl.TextSize = 12
        lbl.TextXAlignment = Enum.TextXAlignment.Left
        lbl.Parent = page
        return lbl
    end

    local function MakeToggle(page, text, default, callback)
        local row = Instance.new("Frame")
        row.Size = UDim2.new(1, 0, 0, 34)
        row.BackgroundColor3 = C.bg2
        row.BorderSizePixel = 0
        row.Parent = page
        local rc = Instance.new("UICorner")
        rc.CornerRadius = UDim.new(0, 8)
        rc.Parent = row

        local lbl = Instance.new("TextLabel")
        lbl.Size = UDim2.new(1, -60, 1, 0)
        lbl.Position = UDim2.new(0, 12, 0, 0)
        lbl.BackgroundTransparency = 1
        lbl.Text = text
        lbl.TextColor3 = C.text
        lbl.Font = Enum.Font.GothamMedium
        lbl.TextSize = 13
        lbl.TextXAlignment = Enum.TextXAlignment.Left
        lbl.Parent = row

        local sw = Instance.new("Frame")
        sw.Size = UDim2.new(0, 40, 0, 20)
        sw.Position = UDim2.new(1, -52, 0.5, -10)
        sw.BackgroundColor3 = default and C.accent or C.bg3
        sw.BorderSizePixel = 0
        sw.Parent = row
        local swc = Instance.new("UICorner")
        swc.CornerRadius = UDim.new(1, 0)
        swc.Parent = sw

        local knob = Instance.new("Frame")
        knob.Size = UDim2.new(0, 16, 0, 16)
        knob.Position = default and UDim2.new(1, -18, 0.5, -8) or UDim2.new(0, 2, 0.5, -8)
        knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
        knob.BorderSizePixel = 0
        knob.Parent = sw
        local kc = Instance.new("UICorner")
        kc.CornerRadius = UDim.new(1, 0)
        kc.Parent = knob

        local state = default
        local function setState(v)
            state = v
            TweenService:Create(sw, TweenInfo.new(0.18, Enum.EasingStyle.Quad), {
                BackgroundColor3 = v and C.accent or C.bg3,
            }):Play()
            TweenService:Create(knob, TweenInfo.new(0.18, Enum.EasingStyle.Quad), {
                Position = v and UDim2.new(1, -18, 0.5, -8) or UDim2.new(0, 2, 0.5, -8),
            }):Play()
            if callback then SafeCall(callback, v) end
        end

        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(1, 0, 1, 0)
        btn.BackgroundTransparency = 1
        btn.Text = ""
        btn.Parent = row
        btn.MouseButton1Click:Connect(function() setState(not state) end)

        return row
    end

    local function MakeSlider(page, text, min, max, default, callback)
        local row = Instance.new("Frame")
        row.Size = UDim2.new(1, 0, 0, 50)
        row.BackgroundColor3 = C.bg2
        row.BorderSizePixel = 0
        row.Parent = page
        local rc = Instance.new("UICorner")
        rc.CornerRadius = UDim.new(0, 8)
        rc.Parent = row

        local lbl = Instance.new("TextLabel")
        lbl.Size = UDim2.new(1, -60, 0, 22)
        lbl.Position = UDim2.new(0, 12, 0, 4)
        lbl.BackgroundTransparency = 1
        lbl.Text = text
        lbl.TextColor3 = C.text
        lbl.Font = Enum.Font.GothamMedium
        lbl.TextSize = 13
        lbl.TextXAlignment = Enum.TextXAlignment.Left
        lbl.Parent = row

        local valLbl = Instance.new("TextLabel")
        valLbl.Size = UDim2.new(0, 50, 0, 22)
        valLbl.Position = UDim2.new(1, -62, 0, 4)
        valLbl.BackgroundTransparency = 1
        valLbl.Text = tostring(default)
        valLbl.TextColor3 = C.accent
        valLbl.Font = Enum.Font.GothamBold
        valLbl.TextSize = 13
        valLbl.TextXAlignment = Enum.TextXAlignment.Right
        valLbl.Parent = row

        local track = Instance.new("Frame")
        track.Size = UDim2.new(1, -24, 0, 6)
        track.Position = UDim2.new(0, 12, 0, 32)
        track.BackgroundColor3 = C.bg3
        track.BorderSizePixel = 0
        track.Parent = row
        local tc = Instance.new("UICorner")
        tc.CornerRadius = UDim.new(1, 0)
        tc.Parent = track

        local fill = Instance.new("Frame")
        fill.Size = UDim2.new((default - min) / (max - min), 