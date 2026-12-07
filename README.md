local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local lp = Players.LocalPlayer

-- ===== цены вида $4K, $80M =====
local MULT = {K = 1e3, M = 1e6, B = 1e9, T = 1e12}

local function withSuffix(num, suf)
    num = tonumber(num)
    if not num then return nil end
    suf = (suf or ""):upper()
    if suf == "" then return num end
    local m = MULT[suf]
    if not m then return nil end   -- незнакомый суффикс: цену не знаем, не покупаем
    return num * m
end

local function parsePrice(text)
    local num, suf = text:match("%$%s*([%d%.]+)%s*(%a*)")
    return withSuffix(num, suf)
end

local function parseAmount(text, default)
    local num, suf = text:match("^%s*([%d%.]+)%s*(%a*)%s*$")
    return withSuffix(num, suf) or default
end

-- ===== реестр подсказок =====
local prompts = {}
local function reg(p)
    if p:IsA("ProximityPrompt") then
        prompts[p] = true
        p.Destroying:Connect(function() prompts[p] = nil end)
    end
end
task.spawn(function()
    for i, d in ipairs(workspace:GetDescendants()) do
        reg(d)
        if i % 5000 == 0 then task.wait() end
    end
end)
workspace.DescendantAdded:Connect(reg)

local function promptPos(p)
    local par = p.Parent
    if not par then return nil end
    if par:IsA("Attachment") then return par.WorldPosition end
    if par:IsA("BasePart") then return par.Position end
    if par:IsA("Model") then
        local ok, cf = pcall(function() return par:GetPivot() end)
        if ok then return cf.Position end
    end
    return nil
end

local function trigger(p)
    if fireproximityprompt then
        local ok = pcall(fireproximityprompt, p)
        if ok then return end
    end
    pcall(function()
        p:InputHoldBegin()
        task.wait(p.HoldDuration + 0.05)
        p:InputHoldEnd()
    end)
end

-- ===== состояние =====
local enabled = false
local minP, maxP = 0, math.huge
local attempts = 0
local lastItem = "-"
local cool = {}
local collapsed = false

-- ===== окно =====
local parent
pcall(function() parent = (gethui and gethui()) or game:GetService("CoreGui") end)
if not parent then parent = lp:WaitForChild("PlayerGui") end
local old = parent:FindFirstChild("AutoBuyUI")
if old then old:Destroy() end

local gui = Instance.new("ScreenGui")
gui.Name = "AutoBuyUI"
gui.ResetOnSpawn = false
gui.Parent = parent

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 260, 0, 250)
frame.Position = UDim2.new(0, 15, 0, 60)
frame.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
frame.BorderSizePixel = 0
frame.ClipsDescendants = true
frame.Parent = gui
Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 10)

-- шапка (видна всегда)
local header = Instance.new("Frame")
header.Size = UDim2.new(1, 0, 0, 30)
header.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
header.BorderSizePixel = 0
header.Parent = frame
Instance.new("UICorner", header).CornerRadius = UDim.new(0, 10)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -96, 1, 0)
title.BackgroundTransparency = 1
title.Text = "Авто-покупка"
title.TextColor3 = Color3.new(1, 1, 1)
title.TextSize = 14
title.Font = Enum.Font.GothamBold
title.Parent = header

local stateBtn = Instance.new("TextButton")
stateBtn.Position = UDim2.new(1, -92, 0, 3)
stateBtn.Size = UDim2.new(0, 58, 0, 24)
stateBtn.BorderSizePixel = 0
stateBtn.TextColor3 = Color3.new(1, 1, 1)
stateBtn.TextSize = 12
stateBtn.Font = Enum.Font.GothamBold
stateBtn.Parent = header
Instance.new("UICorner", stateBtn).CornerRadius = UDim.new(0, 6)

local minBtn = Instance.new("TextButton")
minBtn.Position = UDim2.new(1, -30, 0, 3)
minBtn.Size = UDim2.new(0, 24, 0, 24)
minBtn.BackgroundColor3 = Color3.fromRGB(80, 80, 100)
minBtn.BorderSizePixel = 0
minBtn.Text = "–"
minBtn.TextColor3 = Color3.new(1, 1, 1)
minBtn.TextSize = 16
minBtn.Font = Enum.Font.GothamBold
minBtn.Parent = header
Instance.new("UICorner", minBtn).CornerRadius = UDim.new(0, 6)

-- тело (прячется при сворачивании)
local body = Instance.new("Frame")
body.Position = UDim2.new(0, 0, 0, 30)
body.Size = UDim2.new(1, 0, 1, -30)
body.BackgroundTransparency = 1
body.Parent = frame

local toggle = Instance.new("TextButton")
toggle.Position = UDim2.new(0, 10, 0, 10)
toggle.Size = UDim2.new(1, -20, 0, 44)
toggle.BorderSizePixel = 0
toggle.TextColor3 = Color3.new(1, 1, 1)
toggle.TextSize = 18
toggle.Font = Enum.Font.GothamBold
toggle.Parent = body
Instance.new("TextLabel").Parent = nil
Instance.new("UICorner", toggle).CornerRadius = UDim.new(0, 8)

local function makeLabel(text, y)
    local l = Instance.new("TextLabel")
    l.Position = UDim2.new(0, 10, 0, y)
    l.Size = UDim2.new(0, 110, 0, 28)
    l.BackgroundTransparency = 1
    l.Text = text
    l.TextColor3 = Color3.fromRGB(230, 230, 230)
    l.TextSize = 13
    l.Font = Enum.Font.Gotham
    l.TextXAlignment = Enum.TextXAlignment.Left
    l.Parent = body
end

local function makeBox(y, placeholder)
    local b = Instance.new("TextBox")
    b.Position = UDim2.new(0, 125, 0, y)
    b.Size = UDim2.new(0, 125, 0, 28)
    b.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
    b.BorderSizePixel = 0
    b.Text = ""
    b.PlaceholderText = placeholder
    b.TextColor3 = Color3.new(1, 1, 1)
    b.PlaceholderColor3 = Color3.fromRGB(140, 140, 150)
    b.TextSize = 14
    b.Font = Enum.Font.Code
    b.ClearTextOnFocus = false
    b.Parent = body
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
    return b
end

makeLabel("Мин. цена:", 66)
local minBox = makeBox(66, "например 1M")
makeLabel("Макс. цена:", 100)
local maxBox = makeBox(100, "например 80M")

local info = Instance.new("TextLabel")
info.Position = UDim2.new(0, 10, 0, 136)
info.Size = UDim2.new(1, -20, 0, 76)
info.BackgroundTransparency = 1
info.TextColor3 = Color3.fromRGB(120, 255, 160)
info.TextSize = 13
info.Font = Enum.Font.Code
info.TextXAlignment = Enum.TextXAlignment.Left
info.TextYAlignment = Enum.TextYAlignment.Top
info.TextWrapped = true
info.Text = ""
info.Parent = body

local function applyBoxes()
    minP = parseAmount(minBox.Text, 0)
    maxP = parseAmount(maxBox.Text, math.huge)
end
minBox.FocusLost:Connect(applyBoxes)
maxBox.FocusLost:Connect(applyBoxes)

local function refreshInfo()
    info.Text = ("Попыток покупки: %d\nПоследний: %s\nFireProximityPrompt: %s")
        :format(attempts, lastItem, fireproximityprompt and "есть" or "нет (запасной способ)")
end

local function setEnabled(v)
    enabled = v
    local text = v and "ВКЛ" or "ВЫКЛ"
    local color = v and Color3.fromRGB(50, 150, 90) or Color3.fromRGB(160, 60, 60)
    toggle.Text = text
    toggle.BackgroundColor3 = color
    stateBtn.Text = text
    stateBtn.BackgroundColor3 = color
end

local function onToggle()
    applyBoxes()
    setEnabled(not enabled)
end
toggle.MouseButton1Click:Connect(onToggle)
stateBtn.MouseButton1Click:Connect(onToggle)

local function setCollapsed(v)
    collapsed = v
    body.Visible = not v
    frame.Size = v and UDim2.new(0, 190, 0, 30) or UDim2.new(0, 260, 0, 250)
    minBtn.Text = v and "+" or "–"
end
minBtn.MouseButton1Click:Connect(function() setCollapsed(not collapsed) end)

setEnabled(false)
setCollapsed(false)
refreshInfo()

-- ===== основной цикл =====
task.spawn(function()
    while gui.Parent do
        task.wait(0.25)
        if enabled then
            local hrp = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
            if hrp then
                for p in pairs(prompts) do
                    if p.Parent and p.Enabled
                        and p.ActionText:lower():find("purchase", 1, true)
                        and (cool[p] or 0) < os.clock() then
                        local pos = promptPos(p)
                        if pos and (pos - hrp.Position).Magnitude <= p.MaxActivationDistance then
                            local price = parsePrice(p.ObjectText)
                            if price and price >= minP and price <= maxP then
                                cool[p] = os.clock() + 2
                                attempts += 1
                                lastItem = p.ObjectText
                                task.spawn(trigger, p)
                                refreshInfo()
                            end
                        end
                    end
                end
            end
        end
    end
end)

-- перетаскивание за заголовок (работает и в свёрнутом виде)
local dragging, dragStart, startPos
title.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        dragging, dragStart, startPos = true, i.Position, frame.Position
    end
end)
UIS.InputChanged:Connect(function(i)
    if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local d = i.Position - dragStart
        frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
    end
end)
UIS.InputEnded:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)
