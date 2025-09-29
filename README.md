local player = game.Players.LocalPlayer
local ReplicatedStorage = game:GetService("ReplicatedStorage")

spawn(function()
    while true do
        wait(0.1) -- velocidad ×10
        local moneyEvent = ReplicatedStorage:FindFirstChild("RemoteEvents") and ReplicatedStorage.RemoteEvents:FindFirstChild("CollectMoney")
        if moneyEvent then
            for i = 1, 10 do
                moneyEvent:FireServer()
            end
        end
    end
end)
