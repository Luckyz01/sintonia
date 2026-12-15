--// Cleus Panel - abas separadas
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Camera = workspace.CurrentCamera
local LP = Players.LocalPlayer

local cfg = {
    aimbot = false, silent = false, esp = false, teamCheck = true,
    fov = 150, smooth = 0.25, bone = "Head",
    fullbright = false, noclip = false, walkSpeed = 16, jumpPower = 50,
    boxESP = true, nameESP = true
}

-- ===== Raiz =====
local gui = Instance.new("ScreenGui")
gui.Name = "CleusPanel"
gui.ResetOnSpawn = false
gui.Parent = LP:WaitForChild("PlayerGui")

local main = Instance.new("Frame")
main.Size = UDim2.new(0, 320, 0, 420)
main.Position = UDim2.new(0, 20, 0.5, -210)
main.BackgroundColor3 = Color3.fromRGB(22, 22, 28)
main.BorderSizePixel = 0
main.Active = true
main.Draggable = true
main.Parent = gui
Instance.new("UICorner", main).CornerRadius = UDim.new(0, 10)

local topBar = Instance.new("Frame")
topBar.Size = UDim2.new(1, 0, 0, 34)
topBar.BackgroundColor3 = Color3.fromRGB(32, 32, 40)
topBar.BorderSizePixel = 0
topBar.Parent = main
local tc = Instance.new("UICorner", topBar); tc.CornerRadius = UDim.new(0, 10)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -10, 1, 0)
title.Position = UDim2.new(0, 10, 0, 0)
title.BackgroundTransparency = 1
title.Texto = "Cleus Panel"
title.TextXAlignment = Enum.TextXAlignment.Left
title.TextColor3 = Color3.fromRGB(180, 180, 255)
title.Font = Enum.Font.GothamBold
title.TextSize = 15
title.Parent = topBar

-- Container de abas
local tabBar = Instance.new("Frame")
tabBar.Size = UDim2.new(1, -20, 0, 30)
tabBar.Position = UDim2.new(0, 10, 0, 42)
tabBar.BackgroundTransparency = 1
tabBar.Parent = main
Instance.new("UIListLayout", tabBar).FillDirection = Enum.FillDirection.Horizontal
Instance.new("UIPadding", tabBar).PaddingLeft = UDim.new(0, 4)

local content = Instance.new("Frame")
content.Size = UDim2.new(1, -20, 1, -95)
content.Position = UDim2.new(0, 10, 0, 78)
content.BackgroundTransparency = 1
content.Parent = main
Instance.new("UIPadding", content).PaddingTop = UDim.new(0, 6)

local function newPage()
    local f = Instance.new("Frame")
    f.Size = UDim2.new(1, 0, 1, 0)
    f.BackgroundTransparency = 1
    f.Visible = false
    f.Parent = content
    local lay = Instance.new("UIListLayout", f)
    lay.Padding = UDim.new(0, 6)
    lay.SortOrder = Enum.SortOrder.LayoutOrder
    return f
end

local pages = {}
local function addTab(name)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, 90, 1, 0)
    btn.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
    btn.Texto = name
    btn.TextColor3 = Color3.fromRGB(220, 220, 220)
    btn.Font = Enum.Font.Gotham
    btn.TextSize = 13
    btn.BorderSizePixel = 0
    btn.Parent = tabBar
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)

    local page = newPage()
    pages[#pages+1] = page
    btn.MouseButton1Click:Connect(function()
        for _, p in ipairs(pages) do p.Visible = false end
        page.Visible = true
        for _, b in ipairs(tabBar:GetChildren()) do
            if b:IsA("TextButton") then b.BackgroundColor3 = Color3.fromRGB(45, 45, 55) end
        end
        btn.BackgroundColor3 = Color3.fromRGB(60, 60, 90)
    end)
    if #pages == 1 then btn:GetPropertyChangedSignal("Parent"):Wait() end
    return page, btn
end

-- ===== Componentes =====
local function section(parent, text)
    local l = Instance.new("TextLabel")
    l.Size = UDim2.new(1, 0, 0, 20)
    l.BackgroundTransparency = 1
    l.Texto = text
    l.TextXAlignment = Enum.TextXAlignment.Left
    l.TextColor3 = Color3.fromRGB(140, 140, 160)
    l.Font = Enum.Font.GothamBold
    l.TextSize = 12
    l.Parent = parent
    return l
end

local function toggle(parent, name, key, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 0, 28)
    btn.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
    btn.Texto = name .. "  [OFF]"
    btn.TextColor3 = Color3.fromRGB(220, 220, 220)
    btn.Font = Enum.Font.Gotham
    btn.TextSize = 13
    btn.BorderSizePixel = 0
    btn.Parent = parent
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)
    btn.MouseButton1Click:Connect(function()
        cfg[key] = not cfg[key]
        btn.Texto = name .. (cfg[key] and "  [ON]" or "  [OFF]")
        btn.BackgroundColor3 = cfg[key] and Color3.fromRGB(55, 110, 55) or Color3.fromRGB(40, 40, 50)
        if callback then callback(cfg[key]) end
    end)
    return btn
end

local function slider(parent, name, key, min, max, def)
    local holder = Instance.new("Frame")
    holder.Size = UDim2.new(1, 0, 0, 46)
    holder.BackgroundColor3 = Color3.fromRGB(30, 30, 38)
    holder.BorderSizePixel = 0
    holder.Parent = parent
    Instance.new("UICorner", holder).CornerRadius = UDim.new(0, 6)

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, -16, 0, 18)
    lbl.Position = UDim2.new(0, 8, 0, 4)
    lbl.BackgroundTransparency = 1
    lbl.Texto = name .. ": " .. def
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.TextColor3 = Color3.fromRGB(220, 220, 220)
    lbl.Font = Enum.Font.Gotham
    lbl.TextSize = 12
    lbl.Parent = holder

    local bar = Instance.new("Frame")
    bar.Size = UDim2.new(1, -16, 0, 6)
    bar.Position = UDim2.new(0, 8, 0, 30)
    bar.BackgroundColor3 = Color3.fromRGB(50, 50, 60)
    bar.BorderSizePixel = 0
    bar.Parent = holder
    Instance.new("UICorner", bar).CornerRadius = UDim.new(1, 0)

    local fill = Instance.new("Frame")
    fill.Size = UDim2.new((def-min)/(max-min), 0, 1, 0)
    fill.BackgroundColor3 = Color3.fromRGB(120, 120, 220)
    fill.BorderSizePixel = 0
    fill.Parent = bar
    Instance.new("UICorner", fill).CornerRadius = UDim.new(1, 0)

    local dragging = false
    local function update(x)
        local rel = math.clamp((x - bar.AbsolutePosition.X) / bar.AbsoluteSize.X, 0, 1)
        local val = math.floor(min + rel * (max - min) + 0.5)
        fill.Size = UDim2.new(rel, 0, 1, 0)
        lbl.Texto = name .. ": " .. val
        cfg[key] = val
    end
    bar.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true; update(i.Position.X)
        end
    end)
    UserInputService.InputEnded:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end
    end)
    UserInputService.InputChanged:Connect(function(i)
        if dragging and i.UserInputType == Enum.UserInputType.MouseMovement then update(i.Position.X) end
    end)
    cfg[key] = def
end

-- ===== Aba Aim =====
local aimPage = addTab("Aim")
section(aimPage, "Combate")
toggle(aimPage, "Aimbot (segurar botao direito)", "aimbot")
toggle(aimPage, "Silent Aim", "silent")
toggle(aimPage, "Team Check", "teamCheck")
section(aimPage, "Ajuste")
slider(aimPage, "FOV", "fov", 20, 500, 150)
slider(aimPage, "Suavidade (x100)", "smooth", 5, 100, 25)
local boneBox = Instance.new("TextBox")
boneBox.Size = UDim2.new(1, 0, 0, 28)
boneBox.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
boneBox.Texto = "Head"
boneBox.PlaceholderText = "Parte (Head/Torso)"
boneBox.TextColor3 = Color3.fromRGB(220, 220, 220)
boneBox.Font = Enum.Font.Gotham
boneBox.TextSize = 13
boneBox.Parent = aimPage
Instance.new("UICorner", boneBox).CornerRadius = UDim.new(0, 6)
boneBox.FocusLost:Connect(function() cfg.bone = boneBox.Texto end)

-- ===== Aba Visual =====
local visPage = addTab("Visual")
section(visPage, "ESP")
toggle(visPage, "ESP Master", "esp")
toggle(visPage, "Caixa", "boxESP")
toggle(visPage, "Nome", "nameESP")
section(visPage, "Cena")
toggle(visPage, "Fullbright", "fullbright", function(on)
    if on then
        local l = Instance.new("Lighting")
        l.Name = "CleusBright"
        l.Brightness = 2
        l.Parent = game:GetService("Lighting")
    else
        local l = game:GetService("Lighting"):FindFirstChild("CleusBright")
        if l then l:Destroy() end
    end
end)

-- ===== Aba Player =====
local plPage = addTab("Player")
section(plPage, "Movimento")
toggle(plPage, "Noclip", "noclip")
slider(plPage, "WalkSpeed", "walkSpeed", 8, 200, 16)
slider(plPage, "JumpPower", "jumpPower", 20, 300, 50)

-- ===== Implementações =====
local boxes = {}
local espFolder = Instance.new("Folder"); espFolder.Parent = gui

local function makeESP(p)
    if p == LP then return end
    local b = Instance.new("Frame")
    b.BackgroundTransparency = 1
    b.BorderSizePixel = 0
    b.Parent = espFolder
    local s = Instance.new("UIStroke"); s.Color = Color3.fromRGB(255, 60, 60); s.Thickness = 1; s.Parent = b
    local n = Instance.new("TextLabel")
    n.Size = UDim2.new(1, 60, 0, 14)
    n.Position = UDim2.new(0, -30, 0, -16)
    n.BackgroundTransparency = 1
    n.TextColor3 = Color3.fromRGB(255, 80, 80)
    n.TextSize = 12
    n.Font = Enum.Font.GothamBold
    n.Texto = p.Name
    n.Parent = b
    boxes[p] = {frame = b, stroke = s, name = n}
end
Players.PlayerAdded:Connect(makeESP)
Players.PlayerRemoving:Connect(function(p) if boxes[p] then boxes[p].frame:Destroy() boxes[p] = nil end end)
for _, p in ipairs(Players:GetPlayers()) do makeESP(p) end

local fovCircle = Instance.new("Frame")
fovCircle.BackgroundTransparency = 1
fovCircle.BorderSizePixel = 0
fovCircle.Parent = gui
Instance.new("UICorner", fovCircle).CornerRadius = UDim.new(1, 0)
local fovStroke = Instance.new("UIStroke", fovCircle)
fovStroke.Color = Color3.fromRGB(180, 180, 255); fovStroke.Thickness = 1

local target = nil
local function getClosest()
    local best, bestDist, bestPart = nil, math.huge, nil
    local camPos = Camera.CFrame.Position
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LP then
            local hp = p.Character and p.Character:FindFirstChild(cfg.bone)
            local hum = p.Character and p.Character:FindFirstChild("Humanoid")
            if hp and hum and hum.Health > 0 then
                if cfg.teamCheck and LP.Team and p.Team and LP.Team == p.Team then continue end
                local sp = Camera:WorldToViewportPoint(hp.Position)
                local sd = (Vector2.new(sp.X, sp.Y) - Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)).Magnitude
                if sd <= cfg.fov then
                    local d = (camPos - hp.Position).Magnitude
                    if d < bestDist then best, bestDist, bestPart = p, d, hp end
                end
            end
        end
    end
    target = best
    return bestPart
end

UserInputService.InputBegan:Connect(function(i, gp)
    if gp then return end
    if i.UserInputType == Enum.UserInputType.MouseButton2 then
        local part = getClosest()
        if part and target then Camera.CFrame = CFrame.new(Camera.CFrame.Position, part.Position) end
    end
end)

if hookmetatable then
    local old = nil
    old = hookmetatable(game, { __index = function(t, k)
        local v = old(t, k)
        if cfg.silent and k == "Hit" and target and target.Character then
            local hp = target.Character:FindFirstChild(cfg.bone)
            if hp then return hp.CFrame end
        end
        return v
    end })
end

-- char hooks
local function onChar(char)
    local hum = char:WaitForChild("Humanoid")
    hum.WalkSpeed = cfg.walkSpeed
    hum.JumpPower = cfg.jumpPower
    hum.UseJumpPower = true
end
if LP.Character then onChar(LP.Character) end
LP.CharacterAdded:Connect(onChar)

-- loop
RunService.RenderStepped:Connect(function()
    local cx, cy = Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2
    fovCircle.Size = UDim2.new(0, cfg.fov*2, 0, cfg.fov*2)
    fovCircle.Position = UDim2.new(0, cx - cfg.fov, 0, cy - cfg.fov)
    fovCircle.Visible = cfg.aimbot or cfg.silent

    if cfg.aimbot and UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2) then
        local part = getClosest()
        if part then
            Camera.CFrame = Camera.CFrame:Lerp(CFrame.new(Camera.CFrame.Position, part.Position), cfg.smooth/100)
        end
    end

    local char = LP.Character
    if char then
        local hum = char:FindFirstChild("Humanoid")
        if hum then
            hum.WalkSpeed = cfg.walkSpeed
            hum.JumpPower = cfg.jumpPower
        end
        if cfg.noclip then
            for _, v in ipairs(char:GetDescendants()) do
                if v:IsA("BasePart") and v.CanCollide then v.CanCollide = false end
            end
        end
    end

    for p, d in pairs(boxes) do
        local c = p.Character
        local hrp = c and c:FindFirstChild("HumanoidRootPart")
        local hum = c and c:FindFirstChild("Humanoid")
        if cfg.esp and hrp and hum and hum.Health > 0 then
            local sp, on = Camera:WorldToViewportPoint(hrp.Position)
            local dist = (Camera.CFrame.Position - hrp.Position).Magnitude
            if on then
                local sc = math.clamp(1500 / dist, 0.5, 3)
                local w, h = 50*sc, 100*sc
                d.frame.Size = UDim2.new(0, w, 0, h)
                d.frame.Position = UDim2.new(0, sp.X - w/2, 0, sp.Y - h/2)
                d.frame.Visible = true
                d.stroke.Enabled = cfg.boxESP
                d.name.Visible = cfg.nameESP
            else d.frame.Visible = false end
        else d.frame.Visible = false end
    end
end)

-- ativa primeira aba
tabBar:GetChildren()[1].BackgroundColor3 = Color3.fromRGB(60, 60, 90)
pages[1].Visible = true
