--[[
    HIDEOUT SCRIPT v2.0
    Delta Executor Compatible
    Loadstring: loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/HideoutScript/main/script.lua"))()
]]

-- Services
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local Workspace = game:GetService("Workspace")
local VirtualUser = game:GetService("VirtualUser")

-- Player
local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")
local rootPart = character:WaitForChild("HumanoidRootPart")

-- Settings
local Settings = {
    Walkspeed = 16,
    JumpPower = 50,
    Noclip = false,
    Fullbright = false,
    KillAura = false,
    AutoFarm = false,
    AutoEat = false,
    ESP = false,
    AutoLoot = false,
    AutoInteract = false,
    AutoSprint = false,
    AutoFish = false,
    AutoChop = false
}

-- GUI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "HideoutScript"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = game.CoreGui

local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 250, 0, 450)
MainFrame.Position = UDim2.new(0, 10, 0, 10)
MainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
MainFrame.BackgroundTransparency = 0.1
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Parent = ScreenGui

local TitleBar = Instance.new("Frame")
TitleBar.Size = UDim2.new(1, 0, 0, 30)
TitleBar.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
TitleBar.BorderSizePixel = 0
TitleBar.Parent = MainFrame

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 1, 0)
Title.BackgroundTransparency = 1
Title.Text = "Hideout Script v2.0"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.Font = Enum.Font.SourceSansBold
Title.TextSize = 16
Title.Parent = TitleBar

local ScrollingFrame = Instance.new("ScrollingFrame")
ScrollingFrame.Size = UDim2.new(1, 0, 1, -30)
ScrollingFrame.Position = UDim2.new(0, 0, 0, 30)
ScrollingFrame.BackgroundTransparency = 1
ScrollingFrame.CanvasSize = UDim2.new(0, 0, 0, 600)
ScrollingFrame.ScrollBarThickness = 4
ScrollingFrame.Parent = MainFrame

-- Function buat toggle
local function CreateToggle(parent, text, yPos, callback)
    local Button = Instance.new("TextButton")
    Button.Size = UDim2.new(1, -20, 0, 25)
    Button.Position = UDim2.new(0, 10, 0, yPos)
    Button.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
    Button.TextColor3 = Color3.fromRGB(255, 255, 255)
    Button.Font = Enum.Font.SourceSans
    Button.TextSize = 14
    Button.Text = text .. " [OFF]"
    Button.BorderSizePixel = 0
    Button.Parent = parent
    
    local enabled = false
    Button.MouseButton1Click:Connect(function()
        enabled = not enabled
        Button.Text = text .. (enabled and " [ON]" or " [OFF]")
        Button.BackgroundColor3 = enabled and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(60, 60, 60)
        callback(enabled)
    end)
    
    return Button
end

-- Function buat slider
local function CreateSlider(parent, text, yPos, min, max, default, callback)
    local Label = Instance.new("TextLabel")
    Label.Size = UDim2.new(1, -20, 0, 20)
    Label.Position = UDim2.new(0, 10, 0, yPos)
    Label.BackgroundTransparency = 1
    Label.Text = text .. ": " .. default
    Label.TextColor3 = Color3.fromRGB(255, 255, 255)
    Label.Font = Enum.Font.SourceSans
    Label.TextSize = 14
    Label.Parent = parent
    
    local Slider = Instance.new("TextButton")
    Slider.Size = UDim2.new(1, -20, 0, 20)
    Slider.Position = UDim2.new(0, 10, 0, yPos + 20)
    Slider.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
    Slider.TextColor3 = Color3.fromRGB(255, 255, 255)
    Slider.Font = Enum.Font.SourceSans
    Slider.TextSize = 12
    Slider.Text = "◀  " .. default .. "  ▶"
    Slider.BorderSizePixel = 0
    Slider.Parent = parent
    
    local value = default
    Slider.MouseButton1Click:Connect(function()
        value = value + 1
        if value > max then value = min end
        Slider.Text = "◀  " .. value .. "  ▶"
        Label.Text = text .. ": " .. value
        callback(value)
    end)
    
    Slider.MouseButton2Click:Connect(function()
        value = value - 1
        if value < min then value = max end
        Slider.Text = "◀  " .. value .. "  ▶"
        Label.Text = text .. ": " .. value
        callback(value)
    end)
    
    return Slider, Label
end

-- Buat UI
local yPos = 10

-- Walkspeed
local speedSlider, speedLabel = CreateSlider(ScrollingFrame, "Walkspeed", yPos, 16, 500, 16, function(v)
    Settings.Walkspeed = v
    humanoid.WalkSpeed = v
end)
yPos = yPos + 50

-- Jump Power
local jumpSlider, jumpLabel = CreateSlider(ScrollingFrame, "Jump Power", yPos, 50, 500, 50, function(v)
    Settings.JumpPower = v
    humanoid.JumpPower = v
end)
yPos = yPos + 50

-- Toggles
CreateToggle(ScrollingFrame, "Noclip", yPos, function(v) Settings.Noclip = v end)
yPos = yPos + 30

CreateToggle(ScrollingFrame, "Fullbright", yPos, function(v) 
    Settings.Fullbright = v
    if v then
        Lighting.Brightness = 2
        Lighting.ClockTime = 12
        Lighting.FogEnd = 100000
    else
        Lighting.Brightness = 1
        Lighting.ClockTime = 14
    end
end)
yPos = yPos + 30

CreateToggle(ScrollingFrame, "Kill Aura", yPos, function(v) Settings.KillAura = v end)
yPos = yPos + 30

CreateToggle(ScrollingFrame, "Auto Farm", yPos, function(v) Settings.AutoFarm = v end)
yPos = yPos + 30

CreateToggle(ScrollingFrame, "Auto Eat", yPos, function(v) Settings.AutoEat = v end)
yPos = yPos + 30

CreateToggle(ScrollingFrame, "Auto Sprint", yPos, function(v) Settings.AutoSprint = v end)
yPos = yPos + 30

CreateToggle(ScrollingFrame, "Auto Fish", yPos, function(v) Settings.AutoFish = v end)
yPos = yPos + 30

CreateToggle(ScrollingFrame, "Auto Chop", yPos, function(v) Settings.AutoChop = v end)
yPos = yPos + 30

CreateToggle(ScrollingFrame, "ESP", yPos, function(v) 
    Settings.ESP = v
    if not v then
        for _, esp in pairs(game.CoreGui:GetDescendants()) do
            if esp.Name == "ESP" then
                esp:Destroy()
            end
        end
    end
end)
yPos = yPos + 30

CreateToggle(ScrollingFrame, "Auto Loot", yPos, function(v) Settings.AutoLoot = v end)
yPos = yPos + 30

CreateToggle(ScrollingFrame, "Auto Interact", yPos, function(v) Settings.AutoInteract = v end)
yPos = yPos + 30

ScrollingFrame.CanvasSize = UDim2.new(0, 0, 0, yPos + 10)

-- ESP System
local function CreateESP(instance, color)
    local BillboardGui = Instance.new("BillboardGui")
    BillboardGui.Name = "ESP"
    BillboardGui.Size = UDim2.new(0, 200, 0, 50)
    BillboardGui.AlwaysOnTop = true
    BillboardGui.StudsOffset = Vector3.new(0, 3, 0)
    BillboardGui.Adornee = instance
    
    local TextLabel = Instance.new("TextLabel", BillboardGui)
    TextLabel.Size = UDim2.new(1, 0, 1, 0)
    TextLabel.BackgroundTransparency = 1
    TextLabel.Text = instance.Name
    TextLabel.TextColor3 = color
    TextLabel.TextStrokeTransparency = 0
    TextLabel.TextStrokeColor3 = Color3.new(0, 0, 0)
    TextLabel.Font = Enum.Font.SourceSansBold
    TextLabel.TextSize = 14
    
    BillboardGui.Parent = game.CoreGui
    return BillboardGui
end

-- Main Loop
RunService.Heartbeat:Connect(function()
    -- Walkspeed & Jump
    if humanoid.WalkSpeed ~= Settings.Walkspeed then
        humanoid.WalkSpeed = Settings.Walkspeed
    end
    if humanoid.JumpPower ~= Settings.JumpPower then
        humanoid.JumpPower = Settings.JumpPower
    end
    
    -- Noclip
    if Settings.Noclip then
        for _, v in pairs(character:GetDescendants()) do
            if v:IsA("BasePart") then
                v.CanCollide = false
            end
        end
    end
    
    -- Auto Sprint
    if Settings.AutoSprint then
        humanoid:ChangeState(Enum.HumanoidStateType.Running)
    end
    
    -- Kill Aura
    if Settings.KillAura then
        for _, v in pairs(Workspace:GetDescendants()) do
            if v:IsA("Model") and v:FindFirstChild("Humanoid") and v:FindFirstChild("HumanoidRootPart") then
                if v ~= character and v.Humanoid.Health > 0 then
                    local distance = (rootPart.Position - v.HumanoidRootPart.Position).Magnitude
                    if distance < 25 then
                        v.Humanoid:TakeDamage(50)
                    end
                end
            end
        end
    end
    
    -- Auto Farm
    if Settings.AutoFarm then
        for _, v in pairs(Workspace:GetDescendants()) do
            if v:IsA("Tool") or v:IsA("Part") then
                local name = v.Name:lower()
                if name:find("wood") or name:find("stone") or name:find("food") or name:find("loot") or name:find("ore") then
                    local distance = (rootPart.Position - v.Position).Magnitude
                    if distance < 100 then
                        rootPart.CFrame = v.CFrame
                        wait(0.1)
                        break
                    end
                end
            end
        end
    end
    
    -- Auto Eat
    if Settings.AutoEat then
        for _, v in pairs(player.Backpack:GetChildren()) do
            if v:IsA("Tool") then
                local name = v.Name:lower()
                if name:find("food") or name:find("eat") or name:find("meat") or name:find("berry") then
                    v.Parent = character
                    v:Activate()
                    wait(0.5)
                    v.Parent = player.Backpack
                    break
                end
            end
        end
    end
    
    -- Auto Fish
    if Settings.AutoFish then
        for _, v in pairs(player.Backpack:GetChildren()) do
            if v:IsA("Tool") and v.Name:lower():find("fish") then
                v.Parent = character
                v:Activate()
                wait(1)
                v.Parent = player.Backpack
                break
            end
        end
    end
    
    -- Auto Chop
    if Settings.AutoChop then
        for _, v in pairs(Workspace:GetDescendants()) do
            if v:IsA("Part") and (v.Name:lower():find("tree") or v.Name:lower():find("wood")) then
                rootPart.CFrame = v.CFrame + Vector3.new(0, 5, 0)
                for _, tool in pairs(player.Backpack:GetChildren()) do
                    if tool:IsA("Tool") and (tool.Name:lower():find("axe") or tool.Name:lower():find("hatchet")) then
                        tool.Parent = character
                        tool:Activate()
                        wait(0.1)
                        tool.Parent = player.Backpack
                    end
                end
                break
            end
        end
    end
    
    -- Auto Loot
    if Settings.AutoLoot then
        for _, v in pairs(Workspace:GetDescendants()) do
            if v:IsA("Tool") or v:IsA("Part") then
                local name = v.Name:lower()
                if name:find("loot") or name:find("item") or name:find("drop") then
                    local distance = (rootPart.Position - v.Position).Magnitude
                    if distance < 50 then
                        rootPart.CFrame = v.CFrame
                        wait(0.1)
                        break
                    end
                end
            end
        end
    end
    
    -- Auto Interact
    if Settings.AutoInteract then
        for _, v in pairs(Workspace:GetDescendants()) do
            if v:IsA("ProximityPrompt") then
                fireproximityprompt(v)
            end
        end
    end
    
    -- ESP
    if Settings.ESP then
        for _, v in pairs(Workspace:GetDescendants()) do
            if v:IsA("Model") and v:FindFirstChild("Humanoid") and v ~= character then
                if not v:FindFirstChild("ESP") then
                    CreateESP(v, Color3.fromRGB(255, 0, 0))
                end
            end
        end
    end
end)

-- Character respawn
player.CharacterAdded:Connect(function(newChar)
    character = newChar
    humanoid = character:WaitForChild("Humanoid")
    rootPart = character:WaitForChild("HumanoidRootPart")
    humanoid.WalkSpeed = Settings.Walkspeed
    humanoid.JumpPower = Settings.JumpPower
end)

-- Anti AFK
spawn(function()
    while true do
        wait(600)
        VirtualUser:CaptureController()
        VirtualUser:ClickButton2(Vector2.new())
    end
end)

print("✅ Hideout Script loaded!")
print("📌 Script by Delta Executor")
