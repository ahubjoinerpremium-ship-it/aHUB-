-- カスタムガラスUI（白基調・小型版）
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "GlassUI"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")

local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 240, 0, 200)
MainFrame.Position = UDim2.new(0.5, -120, 0.05, 0)
MainFrame.BackgroundColor3 = Color3.fromRGB(240, 245, 255)
MainFrame.BackgroundTransparency = 0.15
MainFrame.BorderSizePixel = 0
MainFrame.Parent = ScreenGui

local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0, 14)
UICorner.Parent = MainFrame

local Shadow = Instance.new("ImageLabel")
Shadow.Size = UDim2.new(1, 20, 1, 20)
Shadow.Position = UDim2.new(0, -10, 0, -10)
Shadow.BackgroundTransparency = 1
Shadow.Image = "rbxassetid://6014261993"
Shadow.ImageColor3 = Color3.fromRGB(180, 200, 230)
Shadow.ImageTransparency = 0.5
Shadow.ScaleType = Enum.ScaleType.Slice
Shadow.SliceCenter = Rect.new(49, 49, 450, 450)
Shadow.ZIndex = 0
Shadow.Parent = MainFrame

local Gloss = Instance.new("Frame")
Gloss.Size = UDim2.new(1, -16, 0, 2)
Gloss.Position = UDim2.new(0, 8, 0, 6)
Gloss.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
Gloss.BackgroundTransparency = 0.4
Gloss.BorderSizePixel = 0
Gloss.Parent = MainFrame

local GlossCorner = Instance.new("UICorner")
GlossCorner.CornerRadius = UDim.new(1, 0)
GlossCorner.Parent = Gloss

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 32)
Title.Position = UDim2.new(0, 0, 0, 5)
Title.BackgroundTransparency = 1
Title.Text = "⚡ Instant Finish Hub"
Title.TextColor3 = Color3.fromRGB(30, 60, 120)
Title.TextSize = 13
Title.Font = Enum.Font.GothamBold
Title.TextXAlignment = Enum.TextXAlignment.Center
Title.Parent = MainFrame

local Divider = Instance.new("Frame")
Divider.Size = UDim2.new(0.85, 0, 0, 1)
Divider.Position = UDim2.new(0.075, 0, 0, 36)
Divider.BackgroundColor3 = Color3.fromRGB(180, 210, 255)
Divider.BackgroundTransparency = 0.3
Divider.BorderSizePixel = 0
Divider.Parent = MainFrame

-- Instant Finish トグル
local ToggleLabel = Instance.new("TextLabel")
ToggleLabel.Size = UDim2.new(0.6, 0, 0, 28)
ToggleLabel.Position = UDim2.new(0.06, 0, 0, 42)
ToggleLabel.BackgroundTransparency = 1
ToggleLabel.Text = "Instant Finish"
ToggleLabel.TextColor3 = Color3.fromRGB(30, 60, 120)
ToggleLabel.TextSize = 12
ToggleLabel.Font = Enum.Font.GothamSemibold
ToggleLabel.TextXAlignment = Enum.TextXAlignment.Left
ToggleLabel.Parent = MainFrame

local ToggleBG = Instance.new("Frame")
ToggleBG.Size = UDim2.new(0, 44, 0, 24)
ToggleBG.Position = UDim2.new(1, -54, 0, 44)
ToggleBG.BackgroundColor3 = Color3.fromRGB(200, 215, 240)
ToggleBG.BorderSizePixel = 0
ToggleBG.Parent = MainFrame

local ToggleBGCorner = Instance.new("UICorner")
ToggleBGCorner.CornerRadius = UDim.new(1, 0)
ToggleBGCorner.Parent = ToggleBG

local Knob = Instance.new("Frame")
Knob.Size = UDim2.new(0, 18, 0, 18)
Knob.Position = UDim2.new(0, 3, 0.5, -9)
Knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
Knob.BorderSizePixel = 0
Knob.Parent = ToggleBG

local KnobCorner = Instance.new("UICorner")
KnobCorner.CornerRadius = UDim.new(1, 0)
KnobCorner.Parent = Knob

local KnobShadow = Instance.new("UIStroke")
KnobShadow.Color = Color3.fromRGB(160, 190, 230)
KnobShadow.Thickness = 1
KnobShadow.Parent = Knob

-- 区切り線2
local Divider2 = Instance.new("Frame")
Divider2.Size = UDim2.new(0.85, 0, 0, 1)
Divider2.Position = UDim2.new(0.075, 0, 0, 78)
Divider2.BackgroundColor3 = Color3.fromRGB(180, 210, 255)
Divider2.BackgroundTransparency = 0.3
Divider2.BorderSizePixel = 0
Divider2.Parent = MainFrame

-- 床設置ラベル
local FloorLabel = Instance.new("TextLabel")
FloorLabel.Size = UDim2.new(0.55, 0, 0, 28)
FloorLabel.Position = UDim2.new(0.06, 0, 0, 85)
FloorLabel.BackgroundTransparency = 1
FloorLabel.Text = "床を設置"
FloorLabel.TextColor3 = Color3.fromRGB(30, 60, 120)
FloorLabel.TextSize = 12
FloorLabel.Font = Enum.Font.GothamSemibold
FloorLabel.TextXAlignment = Enum.TextXAlignment.Left
FloorLabel.Parent = MainFrame

-- 床設置トグル
local FloorBG = Instance.new("Frame")
FloorBG.Size = UDim2.new(0, 44, 0, 24)
FloorBG.Position = UDim2.new(1, -54, 0, 88)
FloorBG.BackgroundColor3 = Color3.fromRGB(200, 215, 240)
FloorBG.BorderSizePixel = 0
FloorBG.Parent = MainFrame

local FloorBGCorner = Instance.new("UICorner")
FloorBGCorner.CornerRadius = UDim.new(1, 0)
FloorBGCorner.Parent = FloorBG

local FloorKnob = Instance.new("Frame")
FloorKnob.Size = UDim2.new(0, 18, 0, 18)
FloorKnob.Position = UDim2.new(0, 3, 0.5, -9)
FloorKnob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
FloorKnob.BorderSizePixel = 0
FloorKnob.Parent = FloorBG

local FloorKnobCorner = Instance.new("UICorner")
FloorKnobCorner.CornerRadius = UDim.new(1, 0)
FloorKnobCorner.Parent = FloorKnob

local FloorKnobShadow = Instance.new("UIStroke")
FloorKnobShadow.Color = Color3.fromRGB(160, 190, 230)
FloorKnobShadow.Thickness = 1
FloorKnobShadow.Parent = FloorKnob

-- 区切り線3
local Divider3 = Instance.new("Frame")
Divider3.Size = UDim2.new(0.85, 0, 0, 1)
Divider3.Position = UDim2.new(0.075, 0, 0, 120)
Divider3.BackgroundColor3 = Color3.fromRGB(180, 210, 255)
Divider3.BackgroundTransparency = 0.3
Divider3.BorderSizePixel = 0
Divider3.Parent = MainFrame

-- Auto Press ラベル
local AutoPressLabel = Instance.new("TextLabel")
AutoPressLabel.Size = UDim2.new(0.6, 0, 0, 28)
AutoPressLabel.Position = UDim2.new(0.06, 0, 0, 127)
AutoPressLabel.BackgroundTransparency = 1
AutoPressLabel.Text = "Auto Press"
AutoPressLabel.TextColor3 = Color3.fromRGB(30, 60, 120)
AutoPressLabel.TextSize = 12
AutoPressLabel.Font = Enum.Font.GothamSemibold
AutoPressLabel.TextXAlignment = Enum.TextXAlignment.Left
AutoPressLabel.Parent = MainFrame

-- Auto Press トグル
local AutoPressBG = Instance.new("Frame")
AutoPressBG.Size = UDim2.new(0, 44, 0, 24)
AutoPressBG.Position = UDim2.new(1, -54, 0, 130)
AutoPressBG.BackgroundColor3 = Color3.fromRGB(200, 215, 240)
AutoPressBG.BorderSizePixel = 0
AutoPressBG.Parent = MainFrame

local AutoPressBGCorner = Instance.new("UICorner")
AutoPressBGCorner.CornerRadius = UDim.new(1, 0)
AutoPressBGCorner.Parent = AutoPressBG

local AutoPressKnob = Instance.new("Frame")
AutoPressKnob.Size = UDim2.new(0, 18, 0, 18)
AutoPressKnob.Position = UDim2.new(0, 3, 0.5, -9)
AutoPressKnob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
AutoPressKnob.BorderSizePixel = 0
AutoPressKnob.Parent = AutoPressBG

local AutoPressKnobCorner = Instance.new("UICorner")
AutoPressKnobCorner.CornerRadius = UDim.new(1, 0)
AutoPressKnobCorner.Parent = AutoPressKnob

local AutoPressKnobShadow = Instance.new("UIStroke")
AutoPressKnobShadow.Color = Color3.fromRGB(160, 190, 230)
AutoPressKnobShadow.Thickness = 1
AutoPressKnobShadow.Parent = AutoPressKnob

-- ステータス表示
local StatusLabel = Instance.new("TextLabel")
StatusLabel.Size = UDim2.new(1, -16, 0, 22)
StatusLabel.Position = UDim2.new(0, 8, 1, -26)
StatusLabel.BackgroundTransparency = 1
StatusLabel.Text = "Status : OFF"
StatusLabel.TextColor3 = Color3.fromRGB(140, 160, 200)
StatusLabel.TextSize = 11
StatusLabel.Font = Enum.Font.Gotham
StatusLabel.TextXAlignment = Enum.TextXAlignment.Center
StatusLabel.Parent = MainFrame

-- ドラッグ機能
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local dragging = false
local dragStart = nil
local startPos = nil

local DragArea = Instance.new("TextButton")
DragArea.Size = UDim2.new(1, 0, 0, 36)
DragArea.Position = UDim2.new(0, 0, 0, 0)
DragArea.BackgroundTransparency = 1
DragArea.Text = ""
DragArea.ZIndex = 5
DragArea.Parent = MainFrame

DragArea.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = MainFrame.Position
    end
end)
DragArea.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)
UIS.InputChanged:Connect(function(input)
    if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
    or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - dragStart
        MainFrame.Position = UDim2.new(
            startPos.X.Scale, startPos.X.Offset + delta.X,
            startPos.Y.Scale, startPos.Y.Offset + delta.Y
        )
    end
end)

-- ===== ロジック =====
local InstantEnabled = false
local FloorEnabled = false
local AutoPressEnabled = false
local tweenService = game:GetService("TweenService")
local connections = {}
local hookedPrompts = {}
local apConns = {}
local apHeartbeat = nil
local floorPart = nil
local floorConn = nil

-- Instant Finish: 手動で押したときだけ即完了
local function setupPrompt(obj)
    if obj:IsA("ProximityPrompt") and not hookedPrompts[obj] then
        hookedPrompts[obj] = true
        obj.HoldDuration = 0
        local c = obj.PromptButtonHoldBegan:Connect(function()
            if InstantEnabled then
                pcall(function() fireproximityprompt(obj) end)
            end
        end)
        table.insert(connections, c)
    end
end

local function startInstant()
    for _, obj in pairs(workspace:GetDescendants()) do
        setupPrompt(obj)
    end
    local c = workspace.DescendantAdded:Connect(function(obj)
        if InstantEnabled then
            task.defer(function() setupPrompt(obj) end)
        end
    end)
    table.insert(connections, c)
end

local function stopInstant()
    for _, c in ipairs(connections) do c:Disconnect() end
    connections = {}
    hookedPrompts = {}
end

local function updateStatus()
    if AutoPressEnabled then
        StatusLabel.Text = "AutoPress : ON ✓"
        StatusLabel.TextColor3 = Color3.fromRGB(255, 160, 60)
    elseif FloorEnabled then
        StatusLabel.Text = "Floor : ON ✓"
        StatusLabel.TextColor3 = Color3.fromRGB(80, 200, 120)
    elseif InstantEnabled then
        StatusLabel.Text = "Instant : ON ✓"
        StatusLabel.TextColor3 = Color3.fromRGB(60, 120, 220)
    else
        StatusLabel.Text = "Status : OFF"
        StatusLabel.TextColor3 = Color3.fromRGB(140, 160, 200)
    end
end

local function setToggle(val)
    InstantEnabled = val
    if val then
        tweenService:Create(ToggleBG, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(80, 140, 255)}):Play()
        tweenService:Create(Knob, TweenInfo.new(0.2), {Position = UDim2.new(0, 23, 0.5, -9)}):Play()
        startInstant()
    else
        tweenService:Create(ToggleBG, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(200, 215, 240)}):Play()
        tweenService:Create(Knob, TweenInfo.new(0.2), {Position = UDim2.new(0, 3, 0.5, -9)}):Play()
        stopInstant()
    end
    updateStatus()
end

-- 床
local FLOOR_SIZE = 10
local RISE_SPEED = 0.05
local RISE_LIMIT = 30

local function startFloor()
    local player = game.Players.LocalPlayer
    local char = player.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    local startY = root.Position.Y - 3
    floorPart = Instance.new("Part")
    floorPart.Name = "PlayerFloor"
    floorPart.Size = Vector3.new(FLOOR_SIZE, 1, FLOOR_SIZE)
    floorPart.Anchored = true
    floorPart.CanCollide = true
    floorPart.Transparency = 0.35
    floorPart.BrickColor = BrickColor.new("Medium stone grey")
    floorPart.Material = Enum.Material.SmoothPlastic
    floorPart.CFrame = CFrame.new(root.Position.X, startY, root.Position.Z)
    floorPart.Parent = workspace
    local targetY = startY + RISE_LIMIT
    local currentY = startY
    local rising = true
    floorConn = RunService.Heartbeat:Connect(function()
        if not FloorEnabled then return end
        local c2 = player.Character
        if not c2 then return end
        local r2 = c2:FindFirstChild("HumanoidRootPart")
        if not r2 then return end
        if rising then
            currentY = currentY + RISE_SPEED
            if currentY >= targetY then currentY = targetY; rising = false end
        end
        floorPart.CFrame = CFrame.new(r2.Position.X, currentY, r2.Position.Z)
    end)
end

local function stopFloor()
    if floorConn then floorConn:Disconnect(); floorConn = nil end
    if floorPart and floorPart.Parent then floorPart:Destroy(); floorPart = nil end
end

local function setFloorToggle(val)
    FloorEnabled = val
    if val then
        tweenService:Create(FloorBG, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(80, 200, 120)}):Play()
        tweenService:Create(FloorKnob, TweenInfo.new(0.2), {Position = UDim2.new(0, 23, 0.5, -9)}):Play()
        startFloor()
    else
        tweenService:Create(FloorBG, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(200, 215, 240)}):Play()
        tweenService:Create(FloorKnob, TweenInfo.new(0.2), {Position = UDim2.new(0, 3, 0.5, -9)}):Play()
        stopFloor()
    end
    updateStatus()
end

-- ===== Auto Press（3重フック最強版） =====
-- フック1: PromptShown  → 範囲内に入った瞬間即fire
-- フック2: PromptButtonHoldBegan → Eキー/タップした瞬間即fire
-- フック3: Heartbeat距離チェック → 0.5秒ごとに範囲内のPromptを全部fire
local hookedAPPrompts = {}
local apCooldown = {}
local AP_INTERVAL = 0.5  -- Heartbeatフックの再発火間隔（秒）

local function apFire(obj)
    if not AutoPressEnabled then return end
    if not obj or not obj.Parent then return end
    local now = tick()
    if apCooldown[obj] and (now - apCooldown[obj]) < AP_INTERVAL then return end
    apCooldown[obj] = now
    obj.HoldDuration = 0
    pcall(function() fireproximityprompt(obj) end)
end

local function setupAutoPrompt(obj)
    if not obj:IsA("ProximityPrompt") then return end
    if hookedAPPrompts[obj] then return end
    hookedAPPrompts[obj] = true
    obj.HoldDuration = 0
    -- フック1: 表示された瞬間
    local c1 = obj.PromptShown:Connect(function()
        apFire(obj)
    end)
    -- フック2: ボタンを押した瞬間
    local c2 = obj.PromptButtonHoldBegan:Connect(function()
        apFire(obj)
    end)
    table.insert(apConns, c1)
    table.insert(apConns, c2)
end

local function startAutoPress()
    local player = game.Players.LocalPlayer

    -- 既存Promptに全フック
    for _, obj in pairs(workspace:GetDescendants()) do
        setupAutoPrompt(obj)
    end
    -- 新規追加Promptにもフック
    local addConn = workspace.DescendantAdded:Connect(function(obj)
        if AutoPressEnabled then
            task.defer(function() setupAutoPrompt(obj) end)
        end
    end)
    table.insert(apConns, addConn)

    -- フック3: Heartbeatで距離チェック（フック1/2が効かないゲーム用）
    apHeartbeat = RunService.Heartbeat:Connect(function()
        if not AutoPressEnabled then return end
        local char = player.Character
        local root = char and char:FindFirstChild("HumanoidRootPart")
        if not root then return end
        local now = tick()
        for _, obj in pairs(workspace:GetDescendants()) do
            if not AutoPressEnabled then break end
            if obj:IsA("ProximityPrompt") and obj.Enabled then
                local part = obj.Parent
                if part and part:IsA("BasePart") then
                    local maxDist = obj.MaxActivationDistance or 10
                    local dist = (root.Position - part.Position).Magnitude
                    if dist <= maxDist then
                        if not apCooldown[obj] or (now - apCooldown[obj]) >= AP_INTERVAL then
                            apCooldown[obj] = now
                            obj.HoldDuration = 0
                            pcall(function() fireproximityprompt(obj) end)
                        end
                    end
                end
            end
        end
    end)
end

local function stopAutoPress()
    for _, c in ipairs(apConns) do c:Disconnect() end
    apConns = {}
    hookedAPPrompts = {}
    apCooldown = {}
    if apHeartbeat then apHeartbeat:Disconnect(); apHeartbeat = nil end
end

local function setAutoPressToggle(val)
    AutoPressEnabled = val
    if val then
        tweenService:Create(AutoPressBG, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(255, 160, 60)}):Play()
        tweenService:Create(AutoPressKnob, TweenInfo.new(0.2), {Position = UDim2.new(0, 23, 0.5, -9)}):Play()
        startAutoPress()
    else
        tweenService:Create(AutoPressBG, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(200, 215, 240)}):Play()
        tweenService:Create(AutoPressKnob, TweenInfo.new(0.2), {Position = UDim2.new(0, 3, 0.5, -9)}):Play()
        stopAutoPress()
    end
    updateStatus()
end

-- Hitboxes
local ToggleHitbox = Instance.new("TextButton")
ToggleHitbox.Size = UDim2.new(1, 0, 1, 0)
ToggleHitbox.BackgroundTransparency = 1
ToggleHitbox.Text = ""
ToggleHitbox.ZIndex = 10
ToggleHitbox.Parent = ToggleBG
ToggleHitbox.MouseButton1Click:Connect(function()
    setToggle(not InstantEnabled)
end)

local FloorHitbox = Instance.new("TextButton")
FloorHitbox.Size = UDim2.new(1, 0, 1, 0)
FloorHitbox.BackgroundTransparency = 1
FloorHitbox.Text = ""
FloorHitbox.ZIndex = 10
FloorHitbox.Parent = FloorBG
FloorHitbox.MouseButton1Click:Connect(function()
    setFloorToggle(not FloorEnabled)
end)

local AutoPressHitbox = Instance.new("TextButton")
AutoPressHitbox.Size = UDim2.new(1, 0, 1, 0)
AutoPressHitbox.BackgroundTransparency = 1
AutoPressHitbox.Text = ""
AutoPressHitbox.ZIndex = 10
AutoPressHitbox.Parent = AutoPressBG
AutoPressHitbox.MouseButton1Click:Connect(function()
    setAutoPressToggle(not AutoPressEnabled)
end)
