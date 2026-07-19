local RunService = game:GetService("RunService")
local Players = game:GetService("Players")

local player = Players.LocalPlayer
local camera = workspace.CurrentCamera

-- ฟังก์ชันค้นหาเป้าหมายที่ใกล้ที่สุด
local function getTarget()
    local nearest, minDistance = nil, 100 -- ระยะล็อก 100 Studs
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= player and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
            local dist = (player.Character.HumanoidRootPart.Position - p.Character.HumanoidRootPart.Position).Magnitude
            if dist < minDistance then
                nearest = p.Character.HumanoidRootPart
                minDistance = dist
            end
        end
    end
    return nearest
end

-- สคริปต์หลักที่สั่งให้กล้องหันตามเป้าหมาย
RunService.RenderStepped:Connect(function()
    local target = getTarget()
    if target then
        camera.CFrame = CFrame.new(camera.CFrame.Position, target.Position)
    end
end)
